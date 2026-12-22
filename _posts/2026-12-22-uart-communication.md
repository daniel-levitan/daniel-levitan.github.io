---
layout: post
title: UART Communication
description: "Establishing serial communication between the STM32 and a computer, including data transmission and reception."
---

# Introduction and objective

## Introduction

So far, all projects I developed have dealt with components already present on the board. In this project, we will start communicating with external equipment.

I will establish serial communication between our STM32F407G board and my computer, using the USART (Universal Synchronous/Asynchronous Receiver/Transmitter) peripheral, configured for asynchronous communication. The physical connection will be established through a USB-to-UART adapter, allowing the board and the computer to exchange data through their respective TX and RX signals.

I will learn the fundamental concepts behind asynchronous serial communication, how the protocol works, how to calculate the transmission rate (baud rate), and how the USART peripheral handles data transmission and reception.

## Objective

Simply stated, the goal of this project is to establish two-way communication between the board and the computer. In other words, send information from the board to be displayed in the computer's terminal, and receive information or commands from the computer to trigger actions on the board.

For instance, during initialization, the board can send a prompt to the terminal. It then waits to receive commands, and reacts to them.

## Expected behavior

As in all projects, the first step is to initialize the hardware we will need. This includes configuring the GPIO pins, clocks, UART peripheral, and interrupts.

The project will be implemented in a series of steps. This will allow me to learn incrementally about interrupts and how the different mechanisms work together, ultimately guiding me toward asynchronous, full-duplex, two-way communication between the board and the computer.

* Single char transmitter: In this stage we simply transmit one character to the terminal. This character will be displayed in the terminal.

* String transmitter: Going one step further, we will transmit a sequence of characters. The terminal will display the complete string.

* Receiver: Now we will receive a sequence of characters from the terminal, representing a command. The board will need to interpret the received command and respond accordingly. We will be able to see different commands and observe how the board responds to each one.

* Full-duplex asynchronous communication: Finally, we will bring transmission and reception together. The terminal will be able to send commands to the board, while the board processes each command and sends a response. Both sides will be able to transmit and receive independently, without requiring each operation to wait for the other to finish.

With one caveat: Characters received while a command is pending are dropped. An RX ring buffer would solve this.

## High-level communication diagram

Below we see how the communication will work.

### Single char transmitter

<div class="mermaid">
---
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: '#dbeafe'
    primaryBorderColor: '#2563eb'
    primaryTextColor: '#1e3a8a'
    lineColor: '#64748b'
---
flowchart LR
    A("<b>STM32F407VG</b><br/><code>char</code>") -->  B
    B("<b>USB-to-UART adapter</b>") --> C
    C("<b>Terminal</b><br/><code>char</code>")

    linkStyle default stroke:#64748b
</div>

### String transmitter

<div class="mermaid">
---
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: '#dbeafe'
    primaryBorderColor: '#2563eb'
    primaryTextColor: '#1e3a8a'
    lineColor: '#64748b'
---
flowchart LR
    A("<b>STM32F407VG</b><br/><code>string</code>") -->  B
    B("<b>USB-to-UART adapter</b>") --> C
    C("<b>Terminal</b><br/><code>string</code>")

    linkStyle default stroke:#64748b
</div>

### Receiver

<div class="mermaid">
---
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: '#dbeafe'
    primaryBorderColor: '#2563eb'
    primaryTextColor: '#1e3a8a'
    lineColor: '#64748b'
---
flowchart LR
    A("<b>Terminal</b><br/><code>string</code>")
    B("<b>USB-to-UART adapter</b>")
    C("<b>STM32F407VG</b><br/><code>string</code>")

    A -->  B
    B --> C

    linkStyle default stroke:#64748b
</div>


### Full-duplex asynchronous communication

<div class="mermaid">
---
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: '#dbeafe'
    primaryBorderColor: '#2563eb'
    primaryTextColor: '#1e3a8a'
    lineColor: '#64748b'
---
flowchart LR
    A("<b>Terminal</b><br/><code>string</code>")
    B("<b>USB-to-UART adapter</b>")
    C("<b>STM32F407VG</b><br/><code>string</code>")


    A e1@ --command--> B
    B e2@ --response--> A

    B e3@ --command--> C
    C e4@ --response--> B

    linkStyle default stroke:#64748b
</div>

# Understanding the relevant hardware

## Physical connection

The first problem I encountered when researching the communication between the board and the computer was that USART communication does not use the same connection I use to program the MCU's flash memory.

After some research, I discovered that the simplest way to establish the physical connection was to use a USB-to-UART adapter. This device allows me to connect the STM32's TX (transmission) and RX (reception) pins to the computer's USB port.

An alternative would have been to solder wires directly to the ST-LINK interface on the Discovery board, but I consider that too risky. I therefore decided to buy an external adapter, specifically one based on the CP2104 chip.

While researching this chip, I came across an acronym I hadn't heard in more than twenty years, TTL (Transistor-Transistor Logic). A little nostalgia!

The other hardware component involved is the GPIO peripheral. It provides the physical pins through which the MCU communicates with external devices. In this project, however, these pins will be configured in alternate-function mode, allowing the USART peripheral to control their signals.

The computer will be used both to receive information from the board and to send commands back to it. The resulting connection will use two signal wires, TX and RX, between the STM32 and the USB-to-UART adapter, with the adapter providing the interface to the computer's USB port.

## USART peripheral

The USART is a dedicated hardware peripheral responsible for serial data transmission and reception. It handles the conversion between parallel data used internally by the MCU and the serial bit stream exchanged through its communication pins.

Below we can see the internal block diagram of the USART. There are a few elements I'd like to emphasize.

Let's start with the dark grey rectangle. It contains the data registers and shift registers involved in transmission and reception.

On the transmitter side, data is first placed in the Transmitter Data Register (TDR). From there, it moves to the Transmit Shifter Register, which serializes the data, sending its bits sequentially through the TX (transmission) pin.

On the receiver side, incoming bits arrive through the RX (reception) pin and are assembled by the Receive Shift Register. Once a complete data word has been received, it is transferred to the Receive Data Register (RDR), where it can be read by the CPU.

Both data paths are connected to the internal bus, allowing the CPU or DMA controller to access data.

On the left side of the diagram, we see the TX and RX signals, together with other signals used for communication and flow control. On the right side, we see the CK (clock) signal, which is used for synchronous communication.

<p align="center">
<img src="/images/blog/uart-communication/USART_block_diagram.png" alt="USART block diagram" width="800">
</p>

The diagram also shows several registers that we will use to configure the USART. We will examine them in more detail when we get to the configuration and implementation sections.

One detail worth noting is that, although the diagram shows separate transmit and receive data paths, the STM32F407 exposes a single data register (USART_DR) to the programmer. The hardware handles the appropriate transmit or receive operation internally.

## GPIO

The GPIO peripheral is another important component in this project. Although it is independent of the USART, it provides the physical pins through which the USART communicates with external devices.

In alternate-function mode, the GPIO pin is connected internally to a peripheral signal, such as UART4 TX or RX. The USART peripheral then controls the signal.

The STM32F407 provides six serial communication peripherals, which can be divided according to their capabilities:

* USART1 and USART6: Support asynchronous and synchronous communication, as well as additional features such as hardware flow control, Smartcard, and IrDA modes.
* USART2 and USART3: Also support asynchronous and synchronous communication, together with additional communication features.
* UART4 and UART5: Support asynchronous communication only.

For this project, I chose UART4, which provides everything we need for asynchronous communication without the additional capabilities of the USART peripherals, such as synchronous communication and hardware flow control.

We now need to decide which GPIO pins will be used to connect UART4 to the external adapter.

Inspecting the [Datasheet](https://www.st.com/resource/en/datasheet/stm32f407vg.pdf), in the Alternate Function Mapping tables, we can see that UART4 TX can be mapped to `PA0` and UART4 RX can be mapped to `PA1`.

The same peripheral can also be mapped to `PC10` (TX) and `PC11` (RX).

This gives us flexibility when selecting the physical connections. We will make this choice when configuring the GPIO pins.

# Understanding how the hardware mechanisms work together

In this section, we will examine how the USART transmits and receives data. We will also explore how these hardware mechanisms work together and how we can rely on them to build our project.

## Transmission

There are several concepts that we need to understand before we start using the USART.

Let's start with the transmission path. It begins with the CPU writing a byte to the Transmit Data Register (TDR). The hardware then moves this byte to the Shift Register, which serializes the data into individual bits. These bits are transmitted sequentially through the TX pin and travel through the USB-to-UART adapter before reaching the destination, in our case, my computer.

Before starting transmission, we need to configure several aspects of the USART.

* **Word length (M)**: Determines the size of the data word. We can choose between 8 and 9 bits. It is important to say that this length includes the parity bit when parity is enabled. An 8-bit word length with parity leaves 7 data bits.
* **Stop bits (STOP)**: Define the number of stop bits at the end of each frame. We can choose among some options:
    - 00: 1 Stop bit
    - 01: 0.5 Stop bit
    - 10: 2 Stop bits
    - 11: 1.5 Stop bit
* **Baud rate (BRR)**: Controls the transmission timing. We will examine this in more detail later in this section.

Note that UART4 and UART5 support only 1 and 2 stop bits.

Before transmission can begin, we need to enable the USART peripheral and its transmitter. This requires setting two control bits in USART_CR1: UE (USART enable) and TE (Transmitter enable).

Let's see the representation of a byte. In this example, we use 8 data bits, no parity, and 1 stop bit.

Frame example:
<div class="mermaid">
---
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: '#dbeafe'
    primaryBorderColor: '#2563eb'
    primaryTextColor: '#1e3a8a'
    lineColor: '#64748b'
---
block
columns 10
    Start("Start")
    D0 D1 D2 D3 D4 D5 D6 D7
    Stop("Stop")

  style Start fill:#dcfce7,stroke:#16a34a,color:#166534
  style Stop fill:#fee2e2,stroke:#dc2626,color:#991b1b
</div>

In this frame, the Least Significant Bit (LSB) is transmitted first. An idle line is represented by a logical HIGH signal, which is also the logical level of a Stop bit.

There are two flags that are relevant to transmission. The Transmit Data Register Empty (TXE) flag is activated when the TDR is empty, indicating that it can accept another byte. This is important because the hardware can transmit one byte while the CPU prepares the next one. This works somewhat like a processor pipeline.

The other flag, Transmission Complete (TC), indicates that the entire transmission has finished, including the stop bit. TC indicates when both TDR and the Shift Register are empty, in other words, the transmission is complete.

### Baud rate

Let's start by inspecting the Functional Diagram in the datasheet. Near the same area we examined in our previous project, we can locate the APB peripheral clock (PCLK).

As we learned from the previous project, there are two important relationships to understand. The first describes the relationship between the system clock (SYSCLK), the AHB clock (HCLK), and the AHB prescaler (HPRE):

$$
HCLK = \frac{SYSCLK}{HPRE}
$$

The second describes the relationship between the APB1 peripheral clock (PCLK1), the AHB clock (HCLK), and the APB1 prescaler (PPRE1):

$$
PCLK1 = \frac{HCLK}{PPRE1}
$$

After reset, the system clock (SYSCLK) uses the HSI oscillator by default. HSI has a frequency of 16 MHz.

The reset value of `HPRE` is `0000`, which means clock not divided. Similarly, the initial value for `PPRE1` is `000`, which also means the clock not divided. Therefore, `PCLK1` is 16 MHz.

According to the Reference Manual (section 30.3.4, "Fractional Baud Rate", page 973), the USART baud rate is calculated using the following formula, where $f_{ck}$ is the peripheral clock supplied to the USART:

$$
\text{TX/RX Baud Rate} = \frac{f_{ck}}{8 \times (2-\text{OVER}8) \times \text{USARTDIV}}
$$

Let's isolate USARTDIV, which we will use to calculate the value to be written to the USART_BRR register:

$$
\text{USARTDIV} = \frac{f_{ck}}{8 \times (2-\text{OVER}8) \times \text{TX/RX Baud Rate}}
$$

Plugging in the $f_{ck} = 16\text{ MHz}$, choosing a baud rate of 115.2 kbaud, and setting `OVER8 = 0`  (oversampling by 16), we get:

$$
\text{USARTDIV} = \frac{16,000,000}{8 \times (2-0) \times \text{115,200}} = 8.68055556
$$

From the result above, the mantissa is 8 and the fractional part is 0.68055556. To calculate the fraction field, we multiply the fractional part by 16:

$$ 0.68055556 \times 16  \approx 11$$

Therefore, the mantissa is 8 and the fraction is 11. The value to be written to USART_BRR is:

$$
\text{BRR} = 8 \times 16 + 11 = 139
$$

With `OVER8 = 0`, the USART_BRR register is divided into two fields: the mantissa, stored in bits [15:4], and the fraction, stored in bits [3:0]. The mantissa is stored directly in the upper bits, while the fractional part is multiplied by 16 to obtain the integer value stored in the lower four bits. Since the register can only hold an integer in the fraction field, we round the result to the nearest integer.

## Reception

The reception path of data is very much like the transmission, but in reverse. The data now originates from my computer, and the serial bits travel to the board through the USB-to-UART adapter. Upon reaching the board, the bits enter through the RX pin. The USART monitors the RX pin and detects incoming frames.

Each arriving bit is shifted into the receive shift register, which assembles the incoming bits into a word. Once the word has been received, it is transferred to the Receive Data Register (RDR), from which the CPU can read it.

For the configuration, this time we need to enable the receiver by setting the Receiver Enable (RE) bit in USART_CR1. As for the status flags, Read Data Register Not Empty (RXNE) is set whenever data is available in the Receive Data Register (RDR). Reading the data register clears this flag.

## Polling versus interrupts

We must recall from our previous project (Timer-Controlled LED) that a polling mechanism repeatedly checks whether a condition has been met so the program can take the appropriate action. In our new project, this means checking the RXNE flag, which indicates that received data is available for us to read.

We would keep reading incoming characters until a complete command is formed according to the protocol we developed. In our case, this means looking for a line terminator. Once the command is complete, we process it, send a response, and then continue polling for incoming data.

<div class="mermaid">
---
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: '#dbeafe'
    primaryBorderColor: '#2563eb'
    primaryTextColor: '#1e3a8a'
    lineColor: '#64748b'
---
flowchart LR
    A(" Check RXNE")
    B("Read incoming characters<br/>  until a line terminator is received")
    A --> B

    linkStyle default stroke:#64748b
</div>

An interrupt works differently. Instead of repeatedly checking a condition, the processor is notified when a specific event occurs. The main program initializes the hardware and continues executing normally. When a byte is received by the USART, an interrupt request is generated, provided the corresponding interrupt is enabled. The processor then executes the Interrupt Service Routine (ISR), which reads the received data from the Receive Data Register (RDR). Once the ISR finishes, the processor returns to the main program and resumes its execution.

<div class="mermaid">
---
config:
  theme: base
  look: classic
  themeVariables:
    primaryColor: '#dbeafe'
    primaryBorderColor: '#2563eb'
    primaryTextColor: '#1e3a8a'
    lineColor: '#64748b'
---
flowchart TB
    A(" Main program executes normally")
    B("USART receives a byte")
    C("Interrupt request")
    D("Interrupt Service Routine (ISR)")
    E("Read RDR and return to main program")
    A --> B
    B --> C
    C --> D
    D --> E

    linkStyle default stroke:#64748b,stroke-width:2px,opacity:1
</div>

When using the interrupt, the USART generates an interrupt request when RXNE becomes set, provided that the RXNEIE bit is enabled and the corresponding interrupt is also enabled in the NVIC.

Interrupts do not make the USART receive data. The hardware receives data regardless of whether we use polling or interrupts. What changes is how the processor becomes aware that data is available.

## Circular buffers

When the main program requests the transmission of a message, an interrupt may occur before the message has been completely transmitted. If the interrupt handler also starts transmitting a different message, the two messages may become interleaved.

This can be a problem because the receiving device may get the characters in the wrong order. To avoid it, we combine two mechanisms. The first is a buffer, every message is stored in it before being transmitted, which preserves the order in which messages are submitted. The second is synchronization, the main program masks the `UART4` interrupt while writing to the buffer, so the ISR can't insert characters in the middle of a message.

In our case, we will use a circular buffer, also called a ring buffer. This structure is a regular array with a fixed capacity. It is called circular because when the indices used to access it reach the end, they wrap around to the beginning. This allows us to reuse the allocated memory continuously without having to move the existing elements.

Besides the array itself, the structure has two indices: head and tail. The head index identifies the next available position where a character can be stored, while the tail index identifies the next character to be retrieved from the buffer. When the buffer is initialized, both indices point to the same position.

To distinguish between a full buffer and an empty one, we leave one position unused. The buffer is considered full when advancing the head index by one position would make it equal to the tail index. We must also account for the situation in which either index reaches the last position of the array. In that case, the next position is the beginning of the array (index 0).

Below we see an example where the head points to position 5 and tail points to position 2. The next push writes to position 5, and then the head advances to the next position after the character is written. The next character is read from position 2, after which the tail is also advanced by one. (`*` means a free slot)

<div class="mermaid">
---
config:
  layout: grid
  grid:
    columnGap: 0
---
flowchart TB
  A["*"]@{ row: 1, column: 1 }
  B["*"]@{ row: 1, column: 2 }
  C@{ row: 1, column: 3 }
  D@{ row: 1, column: 4 }
  E@{ row: 1, column: 5 }
  F["*"]@{ row: 1, column: 6 }
  G["*"]@{ row: 1, column: 7 }

  TAIL["tail = 2"]@{ row: 0, column: 3}
  HEAD["head = 5"]@{ row: 0, column: 6}

  TAIL --> C
  HEAD --> F

  style HEAD fill:None,stroke:None
  style TAIL fill:None,stroke:None
  style A fill:#E7F3F7
  style B fill:#E7F3F7
  style F fill:#E7F3F7
  style G fill:#E7F3F7

  style C fill:#B0F96A
  style D fill:#B0F96A
  style E fill:#B0F96A
</div>
<div style="display: grid; grid-template-columns: repeat(7, 1fr);
            text-align: center; font-size: 12px; color: #64748b;
            margin-top: 2px;">
    <span>0</span>
    <span>1</span>
    <span>2</span>
    <span>3</span>
    <span>4</span>
    <span>5</span>
    <span>6</span>
</div>

Another configuration is shown below.

<div class="mermaid">
---
config:
  layout: grid
  grid:
    columnGap: 0
---
flowchart TB
  HEAD --> D
  TAIL --> G

  A@{ row: 1, column: 1 }
  B@{ row: 1, column: 2 }
  C@{ row: 1, column: 3 }
  D["*"]@{ row: 1, column: 4 }
  E["*"]@{ row: 1, column: 5 }
  F["*"]@{ row: 1, column: 6 }
  G@{ row: 1, column: 7 }

  TAIL["tail = 6"]@{ row: 0, column: 7}
  HEAD["head = 3"]@{ row: 0, column: 4}

  style HEAD fill:None,stroke:None
  style TAIL fill:None,stroke:None
  style A fill:#B0F96A
  style B fill:#B0F96A
  style C fill:#B0F96A

  style D fill:#E7F3F7
  style E fill:#E7F3F7
  style F fill:#E7F3F7

  style G fill:#B0F96A
</div>
<div style="display: grid; grid-template-columns: repeat(7, 1fr);
            text-align: center; font-size: 12px; color: #64748b;
            margin-top: 2px;">
    <span>0</span>
    <span>1</span>
    <span>2</span>
    <span>3</span>
    <span>4</span>
    <span>5</span>
    <span>6</span>
</div>

In this second example, the data has wrapped around and started being placed at the beginning of the buffer after reaching the last position and returning to index 0. The next character to be read is at position 6, followed by positions 0, 1, and 2. The next available position for writing is position 3.

## Producer-consumer architecture

Now that we have a buffer, we can introduce the two actors that use it. The first actor generates data and places it in the buffer. This is called the producer.

The second actor is someone who retrieves data from the buffer and processes it. This one is called the consumer.

In our implementation, the main program acts as the producer, generating messages and responses that are stored in the circular buffer. The RX interrupt handler also acts as a producer, adding the echoed characters and newlines to the same buffer.

The USART TX interrupt handler acts as the consumer, retrieving one character at a time and transmitting it through the TX pin.

In our case we haven't implemented a ring buffer for reception. However, if we were to implement one, the RX interrupt handler would act as the producer, placing received characters into the ring buffer. The main program would then act as the consumer, retrieving those characters and processing the commands.

The diagram below depicts the producer-consumer for our application.

<div class="mermaid">
---
config:

  flowchart:
    minNodeWidth: 320
    wrappingWidth: 320
    rankSpacing: 45
---
flowchart TB
    A("<b>Producer</b><br/>Main program<br/>Generates messages and responses")
    B("<b>Circular buffer</b><br/>Temporary Storage · FIFO Order")
    C("<b>Consumer</b><br/>USART TX interrupt handler<br/>Retrieves and transmits characters")

    A --> B
    B --> C


    style A fill:#DEE9FC, stroke:none
    style B fill:#FCFCFC, stroke:none
    style C fill:#E2FBE8, stroke:none
</div>

## Overall operation

When we first turn on the system, a prompt will be sent from the board to the external hardware. The main program will generate the prompt and place it in the circular buffer, following the producer-consumer architecture we just discussed.

The USART TX interrupt handler will retrieve the characters from the buffer and write them to the USART for transmission through the TX pin. On the other side, the user can issue commands, which travel through the USB-to-UART adapter and reach the USART.

Once a character has been received and transferred to the Receive Data Register (RDR), the RXNE flag is set. If the corresponding interrupts are enabled, this generates an interrupt request that notifies the CPU.

The interrupt handler reads the received characters and accumulates them until a complete command is received. The main program then processes the command and sends a response through the UART to inform the user of the result.

We also need to handle an error condition in which a command exceeds the expected maximum length.

# Implementation

In order to better understand the USART functionality, I started with a simple example and gradually expanded it. I chose polling as the initial approach. With this method, the CPU repeatedly checks the peripheral's status flags to determine whether it is ready to transmit or receive a character. This is known as busy-waiting, since the CPU remains occupied checking the condition until the operation can proceed.

After having a working version using polling, I implemented an interrupt-based version. This approach allows the CPU to perform other tasks while waiting for USART events, executing the corresponding interrupt handler when an event requires attention. For our application, this is a more efficient way to use the hardware.

## Hardware configuration

Regardless of whether using polling or interrupts, some hardware configuration is common to both approaches. This section covers this configuration.

### Clocks

We need to enable the clocks for three peripherals: `UART4`, `GPIOC`, and `GPIOD`. The GPIO port will be used to configure the pins that serve as `UART4`'s TX and RX signals.

We start by inspecting the [STM32F407VG Datasheet](https://www.st.com/resource/en/datasheet/stm32f407vg.pdf), on page 20, in section 3, "Functional Overview". There, we see that `UART4` is connected to the `APB1` bus.

<p align="center">
<img src="/images/blog/uart-communication/UART4_bus.png" alt="UART4 bus" width="400">
</p>

That covers the `UART4` clock. To know which GPIO clock to enable, we first need to choose the TX and RX pins. `UART4` can be mapped to GPIOA or GPIOC, and we choose the latter to avoid conflicts with the USER button on `PA0`.

Looking at the same "Functional Overview", in the section regarding the GPIOs, we see that `GPIOC` is connected to the `AHB1` bus.

<p align="center">
<img src="/images/blog/uart-communication/GPIOC_bus.png" alt="GPIOC bus" width="400">
</p>

We find `UART4`'s position in the `RCC_APB1ENR` register, at bit 19:

<p align="center">
<img src="/images/blog/uart-communication/RCC_APB1ENR.png" alt="RCC_APB1ENR" width="800">
</p>

And in the `RCC_AHB1ENR` register, bit 2:

<p align="center">
<img src="/images/blog/uart-communication/RCC_AHB1ENR.png" alt="RCC_AHB1ENR" width="800">
</p>

We are also going to use the green LED as in the previous projects, bit 3.

We have the lines below:

```c
/* Enabling clocks */
RCC->APB1ENR |= (1U << 19);     /* UART4 */
RCC->AHB1ENR |= (1U << 2);      /* GPIOC */
RCC->AHB1ENR |= (1U << 3);      /* GPIOD */
```

### Configuring GPIO

We need to do two things here, the first is to configure the GPIO port C pins `PC10` and `PC11` to operate in the alternate function mode. Then, we need to map them to the `UART4` TX and RX signals, respectively.

We configure the alternate function mode using the MODER register. Each pin is controlled by a two-bit field, so we first clear the fields corresponding to `PC10` and `PC11`, and then we set both to `10`. We can find the corresponding bit positions in the  `GPIOC_MODER` register.

<p align="center">
<img src="/images/blog/uart-communication/GPIOC_moder.png" alt="GPIOC_moder" width="800">
</p>

And right below, we find the available modes:

<p align="center">
<img src="/images/blog/uart-communication/GPIOC_modes.png" alt="GPIOC_modes" width="600">
</p>

We clear the values and then set them.

```c
/* Selecting PC10 and PC11 operating mode (alternate function) */
/* PC10 is TX, PC11 is RX */
GPIOC->MODER &= ~(3U << 20); /* Clear bits 20:21 */
GPIOC->MODER |= (2U << 20);  /* PC10 */

GPIOC->MODER &= ~(3U << 22); /* Clear bits 22:23 */
GPIOC->MODER |= (2U << 22);  /* PC11 */
```

Next, we need to select which alternate function is connected to each pin. On page 66 of the datasheet, in the table "Alternate function mapping (continued)", we find the following entries:

<p align="center">
<img src="/images/blog/uart-communication/AF_mapping_shrunk.png" alt="AF mapping" width="800">
</p>

The table shows that `PC10` and `PC11` can be assigned to the `UART4` TX and RX signals, respectively. Both use alternate function 8 (`AF8`), which is what the following code configures:

```c
/* Mapping PC10 and PC11 to AF8 */
GPIOC->AFR[1] &= ~((0xFU << 8) | (0xFU << 12));
GPIOC->AFR[1] |= (8U << 8) | (8U << 12); /* PC10 and PC11 are respectively set to 1000 (AF8) */
```

The wiring is crossed: `PC10` (TX) connects to the adapter's RXD, and `PC11` (RX) to its TXD. The grounds must also be connected.

The remaining configuration is similar to that in previous projects. It concerns `PD12`, which controls the green LED.

```c
/* Setting PD12 to output mode */
GPIOD->MODER &= ~(3U << 24);  /* Clear bits 24:25 */
GPIOD->MODER |= (1U << 24);   /* Set bits 24:25 to 01 */

/* Resetting PD12, turning the green LED off */
GPIOD->BSRR = (1U << 28);
```

### Configuring the USART frame and baud rate

We will now configure three parameters: the word length (M), the number of stop bits (STOP), and the baud rate (BRR).

To configure these parameters, we need to inspect two control registers (`CR1` and `CR2`), as well as the baud rate register (`BRR`). Let's start with `USART_CR1`:

<p align="center">
<img src="/images/blog/uart-communication/USART_CR1.png" alt="USART CR1" width="800">
</p>

<p align="center">
<img src="/images/blog/uart-communication/USART_CR1_bit_M.png" alt="Bit M" width="600">
</p>

Here we see the `M` bit, which determines the word length. In our case, we will use 8-bit words, so we leave this bit cleared (`M = 0`).

<p align="center">
<img src="/images/blog/uart-communication/USART_CR2.png" alt="USART CR2" width="800">
</p>

We use the `STOP` field in this register to select the number of stop bits. In our case, we choose one stop bit (`STOP = 00`).

<p align="center">
<img src="/images/blog/uart-communication/USART_CR2_bit_STOP.png" alt="Bit STOP" width="600">
</p>

Finally, we use the `BRR` register to configure the baud rate.

<p align="center">
<img src="/images/blog/uart-communication/USART_BRR.png" alt="USART BRR" width="800">
</p>

The following code applies all three settings:

```c
/* UART frame format */
UART4->CR1 &= ~(1U << 12); 	     /* Select 8-bit word length (M = 0) */
UART4->CR2 &= ~(3U << 12);      /* Select 1 stop bit (STOP = 00) */

UART4->BRR = (139U << 0);       /* Set baud rate to 115200 */
```

### Enabling the USART, transmitter and receiver

We are now at the final step before transmitting data. For that, we need to enable the transmitter and the USART peripheral. Once they are enabled, we can send data by writing to the data register.

We find the TE, RE, and UE bits in the USART_CR1 register, which was shown in the previous section. Their definitions are shown below, starting with TE:

<p align="center">
<img src="/images/blog/uart-communication/USART_CR1_bit_TE.png" alt="Bit TE" width="600">
</p>

Here we have RE:

<p align="center">
<img src="/images/blog/uart-communication/USART_CR1_bit_RE.png" alt="Bit RE" width="600">
</p>

And UE:

<p align="center">
<img src="/images/blog/uart-communication/USART_CR1_bit_UE.png" alt="Bit UE" width="600">
</p>

The Data Register is shown below:

<p align="center">
<img src="/images/blog/uart-communication/USART_DR.png" alt="USART DR" width="600">
</p>

And here is the Status Register:

<p align="center">
<img src="/images/blog/uart-communication/USART_SR.png" alt="USART SR" width="800">
</p>

We are specifically interested in the TC bit, which indicates that the transmission is complete:

<p align="center">
<img src="/images/blog/uart-communication/USART_SR_bit_TC.png" alt="Bit TC" width="600">
</p>

This is a simplified test sequence.

```c
UART4->CR1 |= (1U << 2);		/* Enable the receiver (RE) */
UART4->CR1 |= (1U << 3);		/* Enable the transmitter (TE) */

UART4->CR1 |= (1U << 13);		/* Enable UART4. UE = 1 */

/* Busy wait for the transmit data register to be empty (TXE). */
while ( (UART4->SR & (1U << 7)) != (1U << 7) );


UART4->DR = 'D';                /* First byte sent */

while ( (UART4->SR & (1U << 6)) != (1U << 6) ); /* Wait for TC == 1. 2^6*/
/* Transmission finished! */
```

## Polling

In the following subsections, we will explore a series of implementations, gradually building towards a complete application that transmits and receives data using polling.

### Transmitting a character

For the first example, we will transmit a single character. The process is straightforward, we wait until the data register is empty and then write the character to it. For completeness, we also wait for the transmission to finish before exiting the main routine.

RM0090 specifies that USART_SR resets to `0x00C0`. That means both `TXE` (bit 7) and `TC` (bit 6) are initially 1.

The code below is the simplest way to send a character to the external hardware.

```c
/* Busy wait for the transmit data register to be empty. TXE. */
while ( (UART4->SR & (1U << 7)) != (1U << 7) );
UART4->DR = 'D';

while ( (UART4->SR & (1U << 6)) != (1U << 6) ); /* Wait for TC == 1. 2^6*/
/* Transmission finished! */
```

We wait for TXE to be set, indicating that the Data Register is empty and can receive data. We then write the character to the Data Register.

Finally, we wait for the transmission to complete, we do that by checking the `TC` flag.

This example sends only one character. To transmit a complete string, we can write a function that takes a string as a parameter and sends it one character at a time. I will also implement a function that writes exactly one character, so we can use to build the string-transmission function.

The function iterates over the string, writing one character at a time to the data register. Before writing each character, it waits until `TXE` indicates that the data register is empty and ready to accept new data.

```c
void uart4_write_char(const char c)
{
	while ((UART4->SR & (1U << 7)) == 0);
	UART4->DR = c;				/* Writes one character to DR */
}

void uart4_write(const char *buffer)
{
	size_t size = strlen(buffer);

	for (size_t i = 0; i < size; i++)
	{
		uart4_write_char(buffer[i]);
	}

	while ( (UART4->SR & (1U << 6)) != (1U << 6) ); /* Wait for TC == 1. 2^6*/
}
```

This function can be called like this:

```c
const char *literal = "Hello, world!";

uart4_write(literal);
```

This completes our polling-based transmission example.

### Enabling the receiver

To enable the USART receiver, we need to set the Receiver Enable (`RE`) bit to 1.

```c
UART4->CR1 |= (1U << 2);		/* Enable the receiver. RE */
```

### Building and processing a command

Receiving a character is similar to the transmitting one. We wait for a status flag (RXNE) to be set to 1, indicating that data is available in the Data Register and can be read.

The function below does just that:

```c
char get_one_char(void)
{
	char received_char;

	/* Wait until RXNE is 1, meaning data is in the data register (DR) */
	while ((UART4->SR & (1U << 5)) == 0);
	received_char = UART4->DR;    /* Read character */

	return received_char;
}
```

We can build on this previous function to assemble commands. First, we need to define how a command is delimited. In our implementation, a command is considered complete when we receive a carriage return ('\r'). I discovered this during testing, the program I was using to send data serially to the board was sending only the carriage return character, contrary to my initial assumption that it would send a newline character ('\n').

The function below assembles a command by reading one character at a time and handling each character according to its value.

```c
bool receive_command(char *command_storage)
{
	uint32_t count = 0;
	bool discarding = false;
	char temp;


	while (1)
	{
		temp = get_one_char();
		if (temp != '\r' && temp != '\n')
		{
			uart4_write_char(temp);
		}

		if (temp == '\r' || temp == '\n')
		{
			uart4_write("\r\n");
			if (discarding)
			{
				return false;
			}
			else
			{
				command_storage[count] = '\0';
				return true;
			}
		}
		else
		{
			if (!discarding)
			{
				if (count >= MAX_CMD_SZ)
				{
					discarding = true;
					count = 0;
					continue;
				}
				command_storage[count] = temp;
				count++;
			}
		}
	}

	return false;
}
```

Another thing I discovered during testing is that I should echo the characters received, except for carriage return and newline. I kept the implementation flexible enough to accept either character as a command terminator, so it can also work with terminals that use a newline ('\n') instead of a carriage return ('\r'). In that case, an extra newline may be read when the terminal sends `\r\n`, causing a new prompt to be displayed.

After echoing the character back to the terminal, we check if we got either of these two  characters, if this was the case, that means that a command was sent. We need then to check if we are discarding commands (in case we exceeded the buffer size), otherwise we can write the end of the command with '\0' and return `true`, indicating we have a valid command (at least a string within the size expected). This command is stored in the parameter `command_storage`.

I also noticed that in this case I need to write a newline, otherwise the prompt keeps writing continuously after the command is issued.

If we are getting any other characters, I again test to check if we are discarding them. If this is the case, nothing is done, otherwise I store the character in the buffer and increase the buffer index. If the number of characters is equal or bigger than the expected size, I turn on the discarding flag and adjust the index of the buffer to the start.

For processing a command, I've written the following function:

```c
void process_command(const char *command)
{
	if (command[0] == '\0')
	{
		return;
	}
	else if (strcmp(command, "led on") == 0)
	{
		led_on();
		uart4_write("OK: LED turned on\r\n");

	}
	else if (strcmp(command, "led off") == 0)
	{
		led_off();
		uart4_write("OK: LED turned off\r\n");
	}
	else
	{
		uart4_write("ERROR: Command not recognized\r\n");
	}
}
```

In this simple project, I first check whether the received command is empty. If it is, we do nothing. Otherwise, I compare it against two simple commands for turning the LED on and off. If neither matches, the command is not recognized.


## Interrupt

For interrupt-driven communication, we need a different approach. The idea is to allow transmission and reception to operate independently, without requiring the main program to continuously monitor either operation. I will describe the overall architecture in the following subsections.

### Transmission using interrupts and the ring buffer

On the transmission side, we will use a ring buffer to queue characters until the USART is ready to transmit them.

```c
/* Ring buffer structure */
typedef struct {
	volatile uint32_t head;
	volatile uint32_t tail;
	char buffer[RING_SZ];
} RingBuffer;
```

Depending on the context, we may want to call `tx_write_char()`, `tx_write()`, or `tx_write_main()`.

```c
bool tx_write_char(char c)
{
    return tx_send(&c, 1);
}

bool tx_write(const char *str)
{
    return tx_send(str, strlen(str));
}

bool tx_write_main(const char *str)
{
    NVIC->ICER[1] = (1U << 20);     /* Disable UART4 IRQ */
    __asm volatile ("dsb" ::: "memory");
    __asm volatile ("isb" ::: "memory");

    bool ok = tx_send(str, strlen(str));

    NVIC->ISER[1] = (1U << 20);     /* Enable UART4 IRQ */
    return ok;
}
```

These functions have different purposes. Since both the main program and the UART interrupt handler can write to the TX ring buffer, we must prevent them from accessing it simultaneously. The `tx_write_main()` function therefore disables the UART4 interrupt while it inserts characters into the buffer.

The `dsb` and `isb` instructions ensure that the interrupt-disable operation takes effect before we access the ring buffer. The compiler memory clobbers prevent the compiler from moving memory accesses across the barriers.

They are all based on the `tx_send()` function. Let's take a look at this function:

```c
static bool tx_send(const char *s, size_t len)
{
    if (!ring_buffer_write(s, len))
        return false;

    UART4->CR1 |= (1U << 7);        /* Enable the TXEIE interrupt */
    return true;
}
```

We place each character of the string we intend to transmit into the ring buffer, provided there is sufficient space. If we successfully enqueue the entire string, we enable the interrupt `TXEIE`.

More specifically, writing to the ring buffer is handled as follows:

```c
/* Ring buffer functions */
bool ring_buffer_write(const char *s, size_t len)
{
	if (len > get_ring_buffer_free_space())
		return false;

	for (size_t i = 0; i < len; i++)
	{
		buffer_push(s[i]);
	}

	return true;
}
```

This function, in turn, uses `buffer_push()` to add each character to the ring buffer.

```c
bool buffer_push(char c)
{
	uint32_t h = ring_buffer.head;
	uint32_t t = ring_buffer.tail;

	uint32_t next = h + 1;

	if (next == RING_SZ)
		next = 0;

	if (next == t)
	{
		return false;
	}

	ring_buffer.buffer[h] = c;
	__asm volatile ("" ::: "memory");  /* Compiler barrier: the buffer write must not be moved */
	ring_buffer.head = next;           /* after the head update */

	return true;
}
```

The `get_ring_buffer_free_space()` function returns the amount of available free space in the ring buffer.

```c
size_t get_ring_buffer_free_space()
{
	size_t used = 0;
	uint32_t h = ring_buffer.head;
	uint32_t t = ring_buffer.tail;

	if (h > t)
		used = h - t;
	else if (h < t)
		used = RING_SZ - t + h;

	return RING_SZ - used - 1;
}
```

Enabling `TXEIE` allows the USART to generate an interrupt request whenever the `TXE` flag is set, indicating that the data register is empty and ready to accept another character.

Inside the UART handler, we check whether the interrupt was triggered by the transmit-data-register-empty condition by testing both the `TXE` status flag and the `TXEIE` interrupt-enable bit.

This is the UART handler for the transmission side:

```c
/* Interrupt handler */
void UART4_IRQHandler(void)
{
	/* Transmission side */
	if ((UART4->SR & (1U << 7)) && (UART4->CR1 & (1U << 7)))  /* TXE is 1 and TXEIE is enabled */
	{
		char c;
		if (buffer_pop(&c))
		{
			UART4->DR = c;    /* Send one char */
		}
		else
		{
			UART4->CR1 &= ~(1U << 7);		   /* Disable the TXEIE interrupt */
		}
	}

	/* Reception side */
	...
}
```

On the transmission side, we try to pop a character from the ring buffer. If one is available, we write it to the DR. The USART hardware then transmits the character by serializing its bits and sending them through the TX pin.

This is the pop function.

```c
bool buffer_pop(char *c)
{
	uint32_t h = ring_buffer.head;
	uint32_t t = ring_buffer.tail;

	if (t == h)
		return false;

	*c = ring_buffer.buffer[t];

	uint32_t next = t + 1;
	if (next == RING_SZ)
		next = 0;
	__asm volatile ("" ::: "memory");  /* Compiler barrier: the buffer read must not be moved */
	ring_buffer.tail = next;           /* after the tail update */

	return true;
}
```

Each time the UART handler is called, we try to pop a character from the ring buffer. If the buffer is empty, the pop operation returns `false`, indicating that we need to disable the `TXEIE` flag. This prevents further transmit-data-register-empty interrupts from being generated until we enable `TXEIE` again.

When there is nothing left to pop, the transmission is finished and we disable `TXEIE`. The negative path is on the writing side, if there isn't enough space, the transmission functions return `false`. In this simple program, we don't handle that error.

### Enabling the `UART4` interrupt

One more thing we need to do is to enable `UART4` interrupt so it can interrupt the processor. In the Reference Manual, section 12.2, "External interrupt/event controller (EXTI)", table 62, we find the correspondent IRQ number, as seen below:

<p align="center">
<img src="/images/blog/uart-communication/table_62.png" alt="NVIC interrupt" width="600">
</p>

We need to enable the correspondent entry, 52:

```c
NVIC->ISER[1] = (1U << 20);     /* Enable NVIC entry. 52 mod 32 is 20 */
```

### Reception using interrupts

Now, onto the reception side. Instead of using a circular buffer, we will use a structure with a fixed size buffer, a member indicating the next free index for writing and three flags.

```c
/* Reception buffer structure */
typedef struct {
    char buffer[MAX_CMD_SZ + 1];
    volatile size_t position;
    volatile bool discarding;
    volatile bool overflow;
    volatile bool command_ready;
} RxBuffer;
```

One flag indicates whether the command is ready to be processed, another indicates if we are in discarding mode, meaning we reached the maximum size and are waiting for a line terminator ('\r' or '\n'). Finally, the overflow flag indicates that the command exceeded the maximum buffer size.

Soon we will see how these flags work together to coordinate the discarding of characters and the preparation of the buffer for the next command. But now, let's analyze the flow.

The reception is enabled in the hardware initialization, there we set the `RXNEIE` bit. From this moment on, we are able to receive characters. Whenever a character is received and transferred to the data register, the `RXNE` flag is set, indicating that data is ready to be read.

```c
UART4->CR1 |= (1U << 5);		/* Enable the RXNEIE interrupt */
```

When `RXNE` is set and `RXNEIE` is enabled, the USART generates an interrupt request. As in the transmission case, we check both the status flag and its interrupt-enable bit to determine whether the interrupt was triggered by a reception event.

```c
/* Interrupt handler */
void UART4_IRQHandler(void)
{
	/* Transmission side */
  ...

	/* Reception side */
	if ((UART4->SR & (1U << 5)) && (UART4->CR1 & (1U << 5)))  /* RXNE is 1 and RXNEIE is enabled */
	{
		rx_acquisition(UART4->DR);  /* Read one char */
	}
}
```

The handler will call the function to acquire characters. In a similar fashion to the polling implementation, we will read a character and deal with it according to what it represents.

```c
void rx_acquisition(char c)
{
	if (rx_buffer.command_ready || (rx_buffer.overflow && !rx_buffer.discarding))
	{
		return;  			/* Do nothing with this character */
	}
	else if (c == '\r' || c == '\n')
	{
		tx_write("\r\n");
		if (rx_buffer.discarding)
		{
			/* Finished discarding. Overflow still need to be handled.  */
			rx_buffer.discarding = false;
		}
		else
		{
			rx_buffer.buffer[rx_buffer.position] = '\0';
			rx_buffer.command_ready = true;
		}
	}
	else
	{
		if (!rx_buffer.discarding)
		{
			if (rx_buffer.position >= MAX_CMD_SZ)
			{
				rx_buffer.discarding = true;
				rx_buffer.overflow = true;
				rx_buffer.position = 0;

				return;
			}
			rx_buffer.buffer[rx_buffer.position] = c;
			rx_buffer.position++;

			tx_write_char(c);    /* Echo character */
		}
	}
}
```

If a command is ready, we leave the function with no action. If an overflow has occurred and we have finished discarding characters, but the main program has not yet handled the error, we also ignore incoming characters. This prevents a new command from being acquired before the overflow is handled.

If we get a carriage return ('\r') or a newline character ('\n'), we check if we are in the discarding mode. If this is the case, that means that we previously exceeded the size of the buffer and we are not acquiring new characters, but we finally reached the end of the input and now we turn off the discarding flag.

On the other hand, if the discarding flag was not set, that means that we reached the final character of a valid command, so we terminate the string with a '\0' character and set the command ready flag. In both cases we need to write back a newline to the user terminal.

Now, if we get any character different from carriage return or newline, we check if we are in discarding mode. If we are discarding, we do nothing with this new character, otherwise, we check if there is still space in the reception buffer.

If there is no more space, we set the discarding and overflow flags to true and set the next character position to 0. By resetting the position to 0, we ensure that the buffer index remains within its bounds. However, while the discarding flag is set, incoming characters are ignored until we receive a line terminator.

If there is space, we write the character to the buffer and advance its position index.

In the main program we, alongside any other actions we may perform, check whether a command is ready. In that case, we execute it and clean the reception buffer to make it ready for the next command.

```c
int main(void)
{
	reset_ring_buffer();
	rx_buff_init();
	led_gpio_init();
	uart4_init();

	tx_write_main("> ");

	for(;;)
	{
		if (rx_buffer.command_ready)
		{
			process_command();
			tx_write_main("> ");
			rx_buff_init();
		}
		else if (rx_buffer.overflow && !rx_buffer.discarding)
		{
			tx_write_main("ERROR: Maximum command size exceeded.\r\n> ");
			rx_buffer.overflow = false;
		}
	}
}
```

If the discarding flag is no longer active but the  overflow flag is set, we know that we have reached the end of an oversized command. Since the command exceeded the buffer capacity, it cannot be processed. We report the error and clear the overflow flag, allowing the reception of a new command.

If we are still discarding or no command is being received, we don't do anything, just check for the previous two special situations.

We also use critical sections to protect access to the transmission ring buffer. There are two possible contexts in which characters can be written to this buffer, the main program and the UART interrupt handler. Since an interrupt can occur while the main program is writing, we must prevent both contexts from modifying the buffer simultaneously.

The `tx_write_main()` function does this by disabling the UART4 interrupt before writing to the buffer and re-enabling it afterward. Inside the interrupt handler, the same interrupt cannot preempt itself, so the ISR can write to the buffer directly.


# Complete implementation and testing

Below we will see all implementations up to the final one.


## Polling

```c
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
#include "stm32f4xx.h"

#if !defined(__SOFT_FP__) && defined(__ARM_FP)
  #warning "FPU is not initialized, but the project is compiling for an FPU. Please initialize the FPU before use."
#endif

#define MAX_CMD_SZ 64    /* Arbitrary command size */

void uart4_init(void);
void led_gpio_init(void);

char get_one_char(void);
bool receive_command(char *command_storage);

void uart4_write_char(const char c);
void uart4_write(const char *buffer);

void process_command(const char *command);
void led_on(void);
void led_off(void);


int main(void)
{
	char command_storage[MAX_CMD_SZ + 1];  /* Accounting for the null character */

	uart4_init();
	led_gpio_init();


	while (1)
	{
		uart4_write("> ");

	    if (receive_command(command_storage))
	        process_command(command_storage);
	    else
	        uart4_write("ERROR: Maximum command size exceeded.\r\n");
	}
}

void uart4_init(void)
{
	/* Enabling clocks */
	RCC->APB1ENR |= (1U << 19);     /* UART4 */
	RCC->AHB1ENR |= (1U << 2);  	/* GPIOC */

	/* Selecting PC10 and PC11 operation mode (alternate function) */
	/* PC10 is TX, PC11 is RX */
	GPIOC->MODER &= ~(3U << 20); /* Clear bits 20:21 */
	GPIOC->MODER |= (2U << 20);  /* PC10 */

	GPIOC->MODER &= ~(3U << 22); /* Clear bits 22:23 */
	GPIOC->MODER |= (2U << 22);  /* PC11 */

	/* Mapping PC10 and PC11 to AF8 */
	GPIOC->AFR[1] &= ~(0xFFU << 8);
	GPIOC->AFR[1] |=  (8U << 8) | (8U << 12);  /* PC10 and PC11 are respectively set to 1000 (AF8) */

	UART4->CR1 |= (1U << 13);		/* Enable UART4. UE = 1 */

	/* UART frame format */
	UART4->CR1 &= ~(1U << 12); 	    /* Choose word to 8 bits. M. */
	UART4->CR2 &= ~(3U << 12);      /* Choose 1 stop bit.  */

	UART4->BRR = (139U << 0);       /* Baud rate. */

	UART4->CR1 |= (1U << 2);		/* Enable the receiver. RE */
	UART4->CR1 |= (1U << 3);		/* Enable the transmitter. TE */
}

void led_gpio_init(void)
{
	/* 1. Enabling GPIOD clock */
	RCC->AHB1ENR |= (1U << 3);

	/* 2. Setting PD12 to output mode via MODER register */
	GPIOD->MODER &= ~(3U << 24);    /* Clear bits 25 and 24 */
	GPIOD->MODER |= (1U << 24);     /* Set bits 25:24 to 01 */

	/* 3. Reseting PD12, turning the green LED off */
	GPIOD->BSRR = (1U << 28);       /* Reset PD12 */
}

char get_one_char(void)
{
	char received_char;

	while ((UART4->SR & (1U << 5)) == 0);   /* Wait until RXNE is 1, meaning data is in the data register (DR) */
	received_char = UART4->DR;				/* Read character */

	return received_char;
}


void process_command(const char *command)
{
	if (command[0] == '\0')
	{
		return;
	}
	else if (strcmp(command, "led on") == 0)
	{
		led_on();
		uart4_write("OK: LED turned on\r\n");

	}
	else if (strcmp(command, "led off") == 0)
	{
		led_off();
		uart4_write("OK: LED turned off\r\n");
	}
	else
	{
		uart4_write("ERROR: Command not recognized\r\n");
	}
}


bool receive_command(char *command_storage)
{
	uint32_t count = 0;
	bool discarding = false;
	char temp;


	while (1)
	{
		temp = get_one_char();
		if (temp != '\r' && temp != '\n')
		{
			uart4_write_char(temp);
		}

		if (temp == '\r' || temp == '\n')
		{
			uart4_write("\r\n");
			if (discarding)
			{
				return false;
			}
			else
			{
				command_storage[count] = '\0';
				return true;
			}
		}
		else
		{
			if (!discarding)
			{
				if (count >= MAX_CMD_SZ)
				{
					discarding = true;
					count = 0;
					continue;
				}
				command_storage[count] = temp;
				count++;
			}
		}
	}

	return false;
}

void uart4_write_char(const char c)
{
	while ((UART4->SR & (1U << 7)) == 0);
	UART4->DR = c;				/* Writes one character to DR */
}

void uart4_write(const char *buffer)
{
	size_t size = strlen(buffer);

	for (size_t i = 0; i < size; i++)
	{
		uart4_write_char(buffer[i]);
	}

	while ( (UART4->SR & (1U << 6)) != (1U << 6) ); /* Wait for TC == 1. 2^6*/
}

void led_on(void)
{
	GPIOD->BSRR = (1U << 12);       /* Set PD12 */
}

void led_off(void)
{
	GPIOD->BSRR = (1U << 28);       /* Reset PD12 */
}
```

The test was done using the `screen` software. I would load the program to the flash memory and then call:

`screen /dev/cu.usbserial-02M655OP 115200`

I would then press the reset button on my board to start the program. This would send the prompt to the terminal and then I was ready to send commands to the board.

<p align="center">
<img src="/images/blog/uart-communication/full_polling_.gif" alt="Polling example" width="800">
</p>

## Interrupt

```c
#include <stdint.h>
#include <string.h>
#include <stdbool.h>
#include "stm32f4xx.h"

#if !defined(__SOFT_FP__) && defined(__ARM_FP)
  #warning "FPU is not initialized, but the project is compiling for an FPU. Please initialize the FPU before use."
#endif


#define MAX_CMD_SZ 64    			/* Arbitrary command size */
#define RING_SZ (4 * MAX_CMD_SZ)

/* Ring buffer structure */
typedef struct {
	volatile uint32_t head;
	volatile uint32_t tail;
	char buffer[RING_SZ];
} RingBuffer;

/* Reception buffer structure */
typedef struct {
    char buffer[MAX_CMD_SZ + 1];
    volatile size_t position;
    volatile bool discarding;
    volatile bool overflow;
    volatile bool command_ready;
} RxBuffer;


/* These variables are used throughout the program */
static RxBuffer rx_buffer;
static RingBuffer ring_buffer;

/* Interrupt handler */
void UART4_IRQHandler(void);

/* Hardware initialization */
void uart4_init(void);
void led_gpio_init(void);

/* Reception buffer functions */
void rx_buff_init(void);
void rx_acquisition(char c);
void process_command(void);

/* Led functions */
void led_on(void);
void led_off(void);

/* Ring buffer functions */
void reset_ring_buffer(void);
bool buffer_push(char c);
bool buffer_pop(char *c);
size_t get_ring_buffer_free_space(void);
bool ring_buffer_write(const char *s, size_t len);

static bool tx_send(const char *s, size_t len);
bool tx_write_main(const char *str);
bool tx_write_char(char c);
bool tx_write(const char *str);


int main(void)
{
	reset_ring_buffer();
	rx_buff_init();
	led_gpio_init();
	uart4_init();

	tx_write_main("> ");

	for(;;)
	{
		if (rx_buffer.command_ready)
		{
			process_command();
			tx_write_main("> ");
			rx_buff_init();
		}
		else if (rx_buffer.overflow && !rx_buffer.discarding)
		{
			tx_write_main("ERROR: Maximum command size exceeded.\r\n> ");
			rx_buffer.overflow = false;
		}
	}
}

/* Interrupt handler */
void UART4_IRQHandler(void)
{
	/* Transmission side */
	if ((UART4->SR & (1U << 7)) && (UART4->CR1 & (1U << 7)))  /* TXE is 1 and TXEIE is enabled */
	{
		char c;
		if (buffer_pop(&c))
		{
			UART4->DR = c;    /* Send one char */
		}
		else
		{
			UART4->CR1 &= ~(1U << 7);		   /* Disable the TXEIE interrupt */
		}
	}

	/* Reception side */
	if ((UART4->SR & (1U << 5)) && (UART4->CR1 & (1U << 5)))  /* RXNE is 1 and RXNEIE is enabled */
	{
		rx_acquisition(UART4->DR);  /* Read one char */
	}
}

/* Hardware initialization */
void led_gpio_init(void)
{
	/* 1. Enabling GPIOD clock */
	RCC->AHB1ENR |= (1U << 3);

	/* 2. Setting PD12 to output mode via MODER register */
	GPIOD->MODER &= ~(3U << 24);    /* Clear bits 25 and 24 */
	GPIOD->MODER |= (1U << 24);     /* Set bits 25:24 to 01 */

	/* 3. Reseting PD12, turning the green LED off */
	GPIOD->BSRR = (1U << 28);       /* Reset PD12 */
}

void uart4_init(void)
{
	/* Enabling clocks */
	RCC->APB1ENR |= (1U << 19);     /* UART4 */
	RCC->AHB1ENR |= (1U << 2);  	/* GPIOC */

	/* Selecting PC10 and PC11 operating mode (alternate function) */
	/* PC10 is TX, PC11 is RX */
	GPIOC->MODER &= ~(3U << 20); /* Clear bits 20:21 */
	GPIOC->MODER |= (2U << 20);  /* PC10 */

	GPIOC->MODER &= ~(3U << 22); /* Clear bits 22:23 */
	GPIOC->MODER |= (2U << 22);  /* PC11 */

	/* Mapping PC10 and PC11 to AF8 */
	GPIOC->AFR[1] &= ~((0xFU << 8) | (0xFU << 12));
	GPIOC->AFR[1] |= (8U << 8) | (8U << 12); /* PC10 and PC11 are respectively set to 1000 (AF8) */

	UART4->CR1 |= (1U << 13);		/* Enable UART4. UE = 1 */

	/* UART frame format */
	UART4->CR1 &= ~(1U << 12); 	    /* Select 8-bit word length (M = 0) */
	UART4->CR2 &= ~(3U << 12);      /* Select 1 stop bit (STOP = 00) */

	UART4->BRR = (139U << 0);       /* Set baud rate to 115200 */

	NVIC->ISER[1] = (1U << 20);     /* Enable NVIC entry. 52 mod 32 is 20 */

	UART4->CR1 |= (1U << 2);		/* Enable the receiver (RE) */
	UART4->CR1 |= (1U << 3);		/* Enable the transmitter (TE) */

	UART4->CR1 |= (1U << 5);		/* Enable the RXNEIE interrupt */
}

/* The only place that copies data into the ring and starts transmission */
static bool tx_send(const char *s, size_t len)
{
    if (!ring_buffer_write(s, len))
        return false;

    UART4->CR1 |= (1U << 7);        /* Enable the TXEIE interrupt */
    return true;
}

/* For main only: the UART4 IRQ is masked while writing */
bool tx_write_main(const char *str)
{
    NVIC->ICER[1] = (1U << 20);     /* Disable UART4 IRQ */
    __asm volatile ("dsb" ::: "memory");
    __asm volatile ("isb" ::: "memory");

    bool ok = tx_send(str, strlen(str));

    NVIC->ISER[1] = (1U << 20);     /* Enable UART4 IRQ */
    return ok;
}

/* For the ISR (and anything already running with UART4 IRQ masked) */
bool tx_write_char(char c)
{
    return tx_send(&c, 1);
}

bool tx_write(const char *str)
{
    return tx_send(str, strlen(str));
}

void rx_buff_init(void)
{
	memset(rx_buffer.buffer, 0, MAX_CMD_SZ + 1);
	rx_buffer.position = 0;
	rx_buffer.discarding = false;
	rx_buffer.overflow = false;

	__asm volatile ("" ::: "memory");
	rx_buffer.command_ready = false;
}

void rx_acquisition(char c)
{
	/* The condition after the OR (||) protects against a race condition when
	 * we get a end of command character but haven't dealt with the overflow yet. */
	if (rx_buffer.command_ready || (rx_buffer.overflow && !rx_buffer.discarding))
	{
		return;  			/* Do nothing with this character */
	}
	else if (c == '\r' || c == '\n')
	{
		tx_write("\r\n");
		if (rx_buffer.discarding)
		{
			/* Finished discarding. Overflow still need to be treated.  */
			rx_buffer.discarding = false;
		}
		else
		{
			rx_buffer.buffer[rx_buffer.position] = '\0';
			rx_buffer.command_ready = true;
		}
	}
	else
	{
		if (!rx_buffer.discarding)
		{
			if (rx_buffer.position >= MAX_CMD_SZ)
			{
				rx_buffer.discarding = true;
				rx_buffer.overflow = true;
				rx_buffer.position = 0;

				return;
			}
			rx_buffer.buffer[rx_buffer.position] = c;
			rx_buffer.position++;

			tx_write_char(c);    /* Echo character */
		}
	}
}

void process_command(void)
{
	if (rx_buffer.buffer[0] == '\0')
	{
		return;
	}
	else if (strcmp(rx_buffer.buffer, "led on") == 0)
	{
		led_on();
		tx_write_main("OK: LED turned on\r\n");

	}
	else if (strcmp(rx_buffer.buffer, "led off") == 0)
	{
		led_off();
		tx_write_main("OK: LED turned off\r\n");
	}
	else
	{
		tx_write_main("ERROR: Command not recognized\r\n");
	}
}

/* Ring buffer functions */
bool ring_buffer_write(const char *s, size_t len)
{
	if (len > get_ring_buffer_free_space())
		return false;

	for (size_t i = 0; i < len; i++)
	{
		buffer_push(s[i]);
	}

	return true;
}

void reset_ring_buffer(void)
{
	memset(ring_buffer.buffer, 0, RING_SZ);
	ring_buffer.head = ring_buffer.tail	= 0;
}

bool buffer_push(char c)
{
	uint32_t h = ring_buffer.head;
	uint32_t t = ring_buffer.tail;

	uint32_t next = h + 1;

	if (next == RING_SZ)
		next = 0;

	if (next == t)
	{
		return false;
	}

	ring_buffer.buffer[h] = c;
	__asm volatile ("" ::: "memory");  /* Compiler barrier: the buffer write must not be moved */
	ring_buffer.head = next;           /* after the head update */

	return true;
}

bool buffer_pop(char *c)
{
	uint32_t h = ring_buffer.head;
	uint32_t t = ring_buffer.tail;

	if (t == h)
		return false;

	*c = ring_buffer.buffer[t];

	uint32_t next = t + 1;
	if (next == RING_SZ)
		next = 0;
	__asm volatile ("" ::: "memory");  /* Compiler barrier: the buffer read must not be moved */
	ring_buffer.tail = next;           /* after the tail update */

	return true;
}

size_t get_ring_buffer_free_space(void)
{
	size_t used = 0;
	uint32_t h = ring_buffer.head;
	uint32_t t = ring_buffer.tail;

	if (h > t)
		used = h - t;
	else if (h < t)
		used = RING_SZ - t + h;

	return RING_SZ - used - 1;
}

void led_on(void)
{
	GPIOD->BSRR = (1U << 12);       /* Set PD12 */
}

void led_off(void)
{
	GPIOD->BSRR = (1U << 28);       /* Reset PD12 */
}
```

The test was done exactly as in the polling version.

<p align="center">
<img src="/images/blog/uart-communication/full_interrupt_.gif" alt="Interrupt example" width="800">
</p>

# Summary and conclusion

In this project, we established two-way communication between the board and a computer using `UART4`. We started by sending a single character, then strings, then receiving commands, all with polling. We then moved to interrupts, with a ring buffer for transmission and flags to coordinate reception.

The main lesson was that once the main program and an ISR share data, we must think about who can interrupt whom. One limitation remains: characters received while a command is pending are dropped. An RX ring buffer would solve this.