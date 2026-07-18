The DMA (Direct Memory Access) controller provides a mechanism to transfer data between two memory locations without requiring direct CPU involvement during each individual data movement.

The controller is configured through memory-mapped registers and executes transfers incrementally through a state machine. Each execution step performs part of the transfer process, allowing the DMA to share system resources with other components.

---

## Memory-Mapped Interface

The DMA controller exposes a set of memory-mapped registers used for configuration, monitoring, and transfer setup.

| Register                     | Access     | Description                                         |
| ---------------------------- | ---------- | --------------------------------------------------- |
| Control Register             | Read/Write | Enables the DMA and configures transfer parameters. |
| Status Register              | Read Only  | Reports the current DMA state and possible errors.  |
| Source Address Register      | Read/Write | Starting memory address from which data is read.    |
| Destination Address Register | Read/Write | Starting memory address where data is written.      |
| Transfer Count Register      | Read/Write | Number of bytes to transfer.                        |

Accessing an address outside the DMA register range is considered invalid.

---

## Transfer Configuration

Before starting a transfer, the DMA must be configured with:

* A valid source address.
* A valid destination address.
* A non-zero transfer count.
* A valid transfer width.
* The DMA enable flag set.

The transfer width defines the amount of data moved in each transfer operation.

Supported transfer sizes:

| Width     | Size    |
| --------- | ------- |
| Byte      | 8 bits  |
| Half-word | 16 bits |
| Word      | 32 bits |

Invalid width configurations cause the DMA to stop and report a configuration error.

---

## Transfer Process

The DMA executes transfers using an internal state machine.

A transfer begins when the DMA is enabled and the controller is in the idle state.

The transfer sequence is:

1. Validate the transfer configuration.
2. Mark the DMA as busy.
3. Read data from the source address.
4. Write the data to the destination address.
5. Update the transfer progress.
6. Repeat until the requested amount of data has been moved.

For 32-bit transfers, the operation is split into two 16-bit accesses:

* Lower half-word transfer.
* Higher half-word transfer.

This allows the DMA to perform word transfers using the available bus operations.

---

## DMA Status

The status register provides information about the current DMA condition.

Possible states include:

| Status              | Description                                                 |
| ------------------- | ----------------------------------------------------------- |
| Busy                | A transfer is currently in progress.                        |
| Configuration Error | The transfer parameters are invalid.                        |
| Alignment Error     | A memory alignment problem occurred during a bus operation. |
| Access Error        | The bus rejected a memory access.                           |

The busy status is cleared automatically when the transfer finishes or when an error occurs.

---

## Transfer Completion

When the requested amount of data has been transferred:

* The DMA busy state is cleared.
* The enable flag is automatically disabled.
* The internal state returns to idle.
* A DMA interrupt is generated.

Software can use the interrupt to detect transfer completion without continuously polling the status register.

---

## Error Handling

The DMA can terminate a transfer due to configuration or bus errors.

### Configuration Errors

A configuration error occurs when:

* The transfer count is zero.
* The transfer count is smaller than the selected transfer width.
* The configured transfer width is unsupported.

---

### Alignment Errors

An alignment error occurs when the bus reports that a memory access does not respect the required address alignment.

---

### Access Errors

An access error occurs when the bus denies a read or write operation.

---

When an error occurs:

* The transfer is stopped.
* The DMA is disabled.
* The busy status is cleared.
* The controller returns to the idle state.
* A DMA interrupt is generated.

---

## Software Usage Flow

A typical software sequence for using the DMA controller is:

1. Configure the source address.
2. Configure the destination address.
3. Set the transfer count.
4. Select the transfer width.
5. Enable the DMA.
6. Wait for the DMA interrupt or check the status register.
7. Handle completion or possible errors.

---

## Interrupt Behavior

The DMA generates an interrupt after:

* A successful transfer completion.
* A configuration error.
* A bus access failure.

The interrupt allows the system software to react to DMA events asynchronously.
