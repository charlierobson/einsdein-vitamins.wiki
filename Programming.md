## Interrupts

### CTC

See:
* Albert Revealed (pdf p32)
* The Source (pdf p140)

| Channel | IO Port | IRQ vector address |
|---|---|---|
| CTC0 | 28h | fb00h |
| CTC1 | 29h | fb02h |
| CTC2 | 2ah | fb04h |
| CTC3 | 2bh | fb06h |

* CTC0 & 1 form the USART's baud rate generator
* 2 & 3 are chained by default in order to deliver a 1hz tick for the 'RTC'.
* Channel 0 has highest interrupt priority

The specified vector addresses are those used by the MOS. They can be anywhere on an 8 byte boundary.

* Time Constant (TC)
  * Loaded into the counter when channel is initialised or when count reaches 0.

* Prescaler
  * Used in timer mode. Divides system clock by 16 or 256.

* Down counter
  * loaded with the TC value when initialised. Decrements to 0 then generates interrupt.

| Bit/Value | 0 | 1 |
|---|---|---|
| 7 | Interrupts disabled | Interrupts enabled |
| 6 | Timer mode | Counter mode |
| 5 | Pre-scaler = 16 | Pre-scaler = 256 |
| 4 | Trigger on falling edge | Trigger on rising edge |
| 3 | Start when TC received | Start when triggered |
| 2 | TC to follow | No TC to follow |
| 1 | - | s/w reset |
| 0 | Set int vector | Set control word |

#### Switch off interrupts for all channels
```
CTCOff:
    LD   B,2  
    LD   A,3  
-:  OUT  (28h),a  
    OUT  (29h),a  
    OUT  (2ah),a  
    OUT  (2bh),a  
    DJNZ {-}  
```