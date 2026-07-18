The FDC exposes its interface to the host system via memory-mapped registers. All interactions with the FDC must happen by reading or writing to these specific addresses.

| Register Name | Mode | Purpose | Description |
| --- | --- | --- | --- |
| `Data` | Read / Write | Data Input/Output | Write command bytes, arguments, and sector bytes. Read data bytes or status result packets. |
| `Control` | Read / Write | Control Register | Manages motor state, active head selection, and DMA behavior. |
| `Status` | Read Only | Status Register | High-level controller state flags (busy, data request, errors). |
| `Error` | Read Only | Error Register | Contains the specific error code when an operation fails. |
| `Track` | Read Only | Current Track | Reflects the physical track location of the drive head. |
| `Sector` | Read Only | Current Sector | Reflects the rotational sector currently beneath the drive head. |
| `DMA addr` | Read / Write | DMA Target Address | A 32-bit (word) pointer configuring where DMA transfers point to. |

### Register Bitmasks

#### Control Register (`FDC_CTRL_ADDR`)

* `Motor`: Drive motor state (1 = ON, 0 = OFF).
* `Head`: Active head selection
* `DMA enabled`: Toggles data transfer mode (1 = DMA Enabled, 0 = Programmed I/O Mode).

#### Status Register (`FDC_STATUS_ADDR`)

* `Busy`: Set when processing a command sequence or mechanical movement.
* `DRQ`: Data Request flag. Indicates a byte is ready to read or write in `FDC_DATA_ADDR`.
* `Error`: Latches to high when an operation encounters a failure.
* `Track0`: Active when the physical head rests at Track 0.
* `Seek done`: Indicates a Seek or Recalibrate sequence finished successfully.
* `Index`: Pulled high briefly when the disk completes a full rotation.
* `Disk in`: Reflects whether a floppy image is safely inside the drive.
* `Write protected`: Drive is read-only.

---

## Command Set Reference

Commands are dispatched by writing a single command byte directly to `FDC_DATA_ADDR`. For multi-byte command strings, any required arguments must follow sequentially through the same address register.

### `Recal`

Resets the drive head back to physical Track 0, spins up the motor, and establishes baseline track coordinates.

* **Arguments:** None.
* **Interrupt Behavior:** Raises an IRQ when `FDC_STATUS_TRACK0` and `FDC_STATUS_SEEK_DONE` flags latch.

### `Seek`

Steps the physical drive head to a specific destination track.

* **Arguments:** 1 Byte (`Track Number`).
* **Interrupt Behavior:** Raises an IRQ once the head aligns over the destination track.

### `Read`

Reads a block from the virtual track/sector layout into memory. Spun-down motors will automatically trigger a spin-up delay prior to alignment.

* **Arguments:** 2 Bytes (`Track Number`, `Sector Number`).
* **Interrupt Behavior:** Raises an IRQ when the final sector byte clears the transfer buffer.

### `Write`

Writes a block from memory to the virtual layout. Fails immediately if the drive latches `FDC_STATUS_WRITE_PROTECTED`.

* **Arguments:** 2 Bytes (`Track Number`, `Sector Number`).
* **Interrupt Behavior:** Raises an IRQ when all sector data hits the virtual platter structure.

### `Format`

Wipes a target track on the current head setting, writing a standard `0xE5` filler throughout all sectors on that path.

* **Arguments:** 1 Byte (`Track Number`).
* **Interrupt Behavior:** Immediately signals an IRQ on completion of one virtual disk rotation (`FDC_ROTATION_TIME_NS`).

### `Status` / `ID`

Requests a 5-byte physical context diagnostic packet from the controller.

* **Arguments:** None.
* **Result Packet Contents:**
1. Byte 0: `Current Track`
2. Byte 1: `Current Head`
3. Byte 2: `Current Sector`
4. Byte 3: `Disk Present Flag` (Non-zero if disk is in)
5. Byte 4: `Write Protected Flag` (Non-zero if read-only)



---

## Communication Protocols

### Command Sequence Flow

All operations must strictly respect the state transitions managed by the controller. Attempting to issue a new command while the controller is handling previous steps will lead to data corruption or missing cycles.

```
[IDLE State] 
     │
     ▼
Write Command Byte ──► [busy set]
     │
     ├──► Requires 1 Arg?  ──► Write Arg 0
     │
     ├──► Requires 2 Args? ──► Write Arg 0 ──► Write Arg 1
     │
     ▼
[Execution Phase]

```

### Data Transfer Mechanics

The FDC handles bulk memory data paths using one of two mutually exclusive execution profiles selected in `Control`.

#### A. Programmed I/O (PIO Mode)

When `DMA enabled` is cleared (0), data must be streamed byte-by-byte through CPU loops.

1. Issue a `Read` or `Write` sequence.
2. Poll `Status` until `DRQ` evaluates to high.
3. Read or write exactly one byte at `Data`.
4. Repeat this loop for the entire block (Sector size).

> ⚠️ **CRITICAL TIMEOUT WARNING:** Once the controller asserts `DRQ`, the host CPU must read or write the data byte before the internal duration expires. Failing to service the register in time forces the controller to abort the execution thread and flag a `Lost data` error code.

#### B. Direct Memory Access (DMA Mode)

When `DMA enabled` is high (1), data paths are offloaded to an internal DMA channel.

1. Populate the target memory physical base address into `DMA addr`.
2. Dispatch your `Read` or `Write` sequence.
3. The controller asserts `DRQ`, automatically programs the source/destination bindings into the system DMA controller, and engages `DMA Enable`.
4. Wait for the hardware interrupt line to pull high, indicating full sector delivery.

---

## Hardware Status & Error Recovery

When things break, the FDC drops out of execution states, wipes the active `Busy` and `DRQ` status bits, places a specific error signature inside `Error`, and throws a target CPU interrupt.

### Register Recovery Mapping

When catching an error interrupt, evaluate the content byte found inside `Error`:

* `Invalid command`: The controller received a byte sequence it didn't recognize.
* `Seek`: The execution loop requested a target track index that exceeds bounds.
* `Record not found`: The requested target sector argument evaluates to 0 or overflows beyond bounds. Also fires if an inner disk data access window crosses outside the physical image file size.
* `Not ready`: Executing search loops on the track when `Disk in` is missing.
* `Write protect`: A write or format command hit the pipeline while `Write protected` was locked.
* `Lost data`: The host processor failed to process an active `DRQ` cycle within the required hardware clock window.