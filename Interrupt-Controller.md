The Interrupt Controller Unit (ICU) is responsible for delivering interrupt requests to the CPU. It provides support for both **Non-Maskable Interrupts (NMI)** and **maskable Interrupt Requests (IRQ)**.

The ICU exposes a small memory-mapped interface that allows software to enable, monitor, and acknowledge interrupt requests.

---

## Memory-Mapped Interface

The ICU exposes the following registers.

| Register             | Access     | Description                                         |
| -------------------- | ---------- | --------------------------------------------------- |
| NMI Status Register  | Read/Write | Indicates the status of the non-maskable interrupt. |
| IRQ Enable Register  | Read/Write | Enables or disables individual IRQ sources.         |
| IRQ Pending Register | Read/Write | Contains the pending IRQ requests.                  |

Accesses outside the register space are considered invalid.

---

## Interrupt Types

The controller manages two classes of interrupts.

### Non-Maskable Interrupt (NMI)

The NMI has the highest priority and cannot be blocked by the CPU interrupt enable flag.

When an NMI is pending:

* It is serviced before any IRQ.
* It is delivered immediately.
* The pending NMI condition is cleared once the interrupt is accepted.

---

### Interrupt Requests (IRQ)

IRQ sources are individually maskable through the IRQ Enable register.

An IRQ is considered **active** only when:

* its pending bit is set, and
* the corresponding enable bit is set.

Disabled IRQs remain pending until they are enabled or cleared by software.

---

## IRQ Priority

When multiple IRQs are active simultaneously, the ICU selects the interrupt with the lowest interrupt number.

This produces a fixed-priority scheme in which lower-numbered IRQs have higher priority than higher-numbered ones.

Only one IRQ is delivered during each interrupt polling operation.

---

## CPU Interrupt Mask

Maskable interrupts are affected by the CPU interrupt enable flag.

When interrupts are disabled by the CPU:

* No IRQ is delivered.
* Pending IRQ requests remain stored in the pending register.

Non-maskable interrupts are not affected by this flag.

---

## Interrupt Acknowledgement

When an IRQ is accepted by the CPU:

* The corresponding pending bit is cleared.
* Control is transferred to the appropriate interrupt vector.

Software does not need to acknowledge an interrupt before it is dispatched by the ICU.

---

## Interrupt Vectors

The controller supports two interrupt vector regions:

* **NMI Vector** — used exclusively for the non-maskable interrupt.
* **IRQ Vector Table** — contains one entry for each IRQ source.
* **INT Vector Table** — contains one entry for each software interrupt source.

For IRQs, the interrupt number determines which entry of the IRQ vector table is used.

---

## Software Usage

A typical software sequence for handling IRQs is:

1. Enable the desired IRQ sources in the IRQ Enable register.
2. Configure the corresponding interrupt handlers in the interrupt vector table.
3. Enable interrupts in the CPU.
4. Wait for interrupt delivery.
5. Execute the interrupt service routine.

---

## Programming Notes

* NMIs always have priority over maskable IRQs.
* Disabled IRQs are not lost; they remain pending until serviced or cleared.
* If multiple IRQs become pending simultaneously, they are serviced one at a time according to their fixed priority.
* Only one IRQ is dispatched during each interrupt polling cycle.
