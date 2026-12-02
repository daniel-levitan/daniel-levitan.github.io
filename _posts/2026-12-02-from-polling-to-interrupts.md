---
layout: post
title: From Polling to Interrupts
description: "Understanding and Handling External Interrupts on the STM32F407."
---

# Introduction

Following on from what I learned in the first project, I continue exploring the MCU, its peripherals, and the mechanisms it provides. In this project, I specifically want to explore how interrupts work and how we can detect and handle them.

# Goal Description

In this second project, my goal is to change the state of an LED by pressing a button.

When the button is pressed, an interrupt will be generated, and the LED's state will change according to its previous state. If the LED is off, it will turn on; if it is on, it will turn off.

<br>

<div class="mermaid">
%%{init: {'theme': 'base', 'themeVariables': {
    'primaryColor': '#dbeafe',
    'primaryBorderColor': '#2563eb',
    'primaryTextColor': '#1e3a8a',
    'lineColor': '#64748b'
}}}%%

flowchart LR    
    A([USER button]) -->|Press| B[MCU]
    B -->|Interrupt handling| C[LED state changes]
    
    %% External input
    style A stroke:#777
    A@{ shape: stadium }
    style A fill:#f3f4f6,stroke:#777,color:#374151,stroke-width:1.5px

    %% Observable output
    C@{ shape: stadium}
    style C fill:#d9f2df,stroke:#39834b,color:#205b30,stroke-width:1.5px

    linkStyle default stroke:#64748b
</div>

<br>

# Understanding the hardware

## GPIO: The Physical interface

Let's first identify the GPIO pins we will need to use. The first one was used in the last project, it is the same green LED. From the previous post:

> *"User `LD4`: The green LED is a user LED connected to the I/O `PD12` of the `STM32F407VGT6`"*

This tells us that the green LED, `LD4`, is connected to `GPIOD` port 12 (`PD12`). We therefore need to enable the clock for `GPIOD` and configure pin 12 as output.

As we saw in the previous project, enabling the GPIO clock requires setting bit 3 of the `RCC AHB1` peripheral clock enable register (`RCC_AHB1ENR`). This is documented in the [Reference Manual (RM0090)](https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), page 243-244. 

We then configure `GPIOx_MODER` for pin 12. Since each pin uses two bits in this register, we need to configure bits 25:24 to `01`, selecting general-purpose output mode.

We should also establish a known initial state for the LED. Let's initialize it as off by clearing pin 12 using the `GPIOD_BSSR` register.

The other component we need to consider is the USER button. We need to read its signal through a GPIO input, so first we need to identify which GPIO pin it is connected to. 

According to the [User Manual - UM1472](https://www.st.com/resource/en/user_manual/um1472-discovery-kit-with-stm32f407vg-mcu-stmicroelectronics.pdf), page 21, section 7.6 "Push Buttons":

> *"`B1 USER`: The user and wake-up buttons are connected to the I/O `PA0` of the `STM32F407VG`."*

According to the naming convention, `PA0` means GPIO port A, pin 0. We need to enable `GPIOA` by setting bit 0 of `RCC_AHB1ENR`. We also need to configure pin 0 as an input using `GPIOA_MODER`, setting bits 1:0 to `00`.

We have now identified and configured the GPIO pins connected to both the LED and the USER button. However, configuring `PA0` as an input is not enough to generate an interrupt. In the next subsection, we'll explore how to connect this pin to the external interrupt system.

## Connecting the button to an external interrupt

In the Reference Manual, page 384, section 12.2.5, "External interrupt/event line mapping", a figure shows how GPIO pins are mapped to external interrupt lines. In our case the signal originating from `PA0` is routed to `EXTI0`. 

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/External_interrupt_GPIO_mapping.png" alt="External Interrupt/event GPIO mapping" width="600">
</p>

As the figure illustrates, `PA0`, `PB0`, ..., `PI0` can all be selected as sources for `EXTI0`, but only one port can be selected at a time. We need to configure this selection so that `PA0` is the source for `EXTI0`.

In the Reference Manual, section 9, "System configuration controller (`SYSCFG`)", we learn that:

> *"**The system configuration controller is mainly used to** remap the memory accessible in the code area, select the Ethernet PHY interface and **manage the external interrupt line connection to the GPIOs.**"*

I've highlighted the part which is relevant to our project. We can make the mapping from `PA0` to `EXTI0` using the SYSCFG controller. In the Reference Manual, section 9.2.3, "SYSCFG external interrupt configuration register 1 (`SYSCFG_EXTICR1`)", provides the information we need. 

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/external_interrupt_configuration_register_1_SYSCFG_EXTICR1.png" alt="External Interrupt Configuration Register" width="600">
</p>

By configuring bits 3:0 of `SYSCFG_EXTICR1` to `0b0000`, we select GPIO port A, making `PA0` the source for `EXTI0`. The clock for SYSCFG must also be enabled.

In the [Datasheet](https://www.st.com/resource/en/datasheet/stm32f407vg.pdf), on page 20, in section 3, "Functional Overview", we can zoom in to find the EXT IT. WKUP (external interrupt):

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/APB2_bus.png" alt="APB2 bus" width="600">
</p>

The diagram shows that SYSCFG is connected to the APB2 bus. This tells us which peripheral clock enable register we need to look at.

As we've seen, SYSCFG is responsible for configuring the mapping between the GPIO pins and the external interrupt lines. To use SYSCFG, we first need to enable its peripheral clock. We can find how to do this in the Reference Manual, page 258, section 7.3.14, "RCC `APB2` peripheral clock enable register (`RCC_APB2ENR`)":

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/RCC_APB2ENR.png" alt="RCC_APB2ENR" width="600">
</p>

The SYSCFG clock is enabled by setting bit 14.

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/SYSCFGEN.png" alt="SYSCFGEN" width="400">
</p>

There is another thing that we need to consider, and it is which signal transition should generate the interrupt. We have two possibilities, we can detect either a rising or falling edge. When the USER button is pressed, the signal on `PA0` transitions from low to high. Therefore, we want to configure the system to detect the rising edge and disable detection of the falling edge.

Two registers control these triggers, both can be found on page 387 of the Reference Manual: the Rising trigger selection register (`EXTI_RTSR`) and the Falling trigger selection register (`EXTI_FTSR`).

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/EXTI_RTSR.png" alt="Rising trigger selection register" width="600">
</p>

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/EXTI_FTSR.png" alt="Falling trigger selection register" width="600">
</p>

We need to set bit 0 in `EXTI_RTSR` and reset bit 0 in `EXTI_FTSR`, both  for line 0. 

We have the hardware prepared now. The next step is to prepare the interrupt. 

## Delivering the interrupt to the processor

To prepare the interrupt, we need to clear the pending flag. We do this by writing `1` to bit 0 of the Pending register (`EXTI_PR`).

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/EXTI_PR.png" alt="Pending register" width="600">
</p>

Now, there are two last configurations we must make before programming the interrupt handler. The first one is to set a mask to the interrupt signals we want to be able to receive.

On the Reference Manual, page 386, section 12.3.1 "Interrupt mask register (EXTI_IMR)" we see:

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/EXTI_IMR.png" alt="Interrupt mask register" width="600">
</p>

We simply need to unmask by setting bit 0 to `1`. Now the interrupt request can pass through the EXTI mask.

The second thing we need to do is enable the Nested Vectored Interrupt Controller (NVIC) to accept interrupts. The NVIC is part of the Cortex-M4 processor core.

In the Reference Manual, section 12.2, "External interrupt/event controller (EXTI)", we find table 62, "Vector table for STM32F405xx/07xx and STM32F415xx/17xx". Entry 20 (position 6) states that `EXTI0` has IRQ number 6.

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/table_62.png" alt="Vector table for STM32F405xx/07xx" width="600">
</p>

Still in the Reference Manual, item 12.1.1 "NVIC features", we are referred to the [Programming Manual PM0214](https://www.st.com/resource/en/programming_manual/pm0214-stm32-cortexm4-mcus-and-mpus-programming-manual-stmicroelectronics.pdf).

In this document, item 4.3.2, "Interrupt set-enable register x (NVIC_ISERx)", we have:

<p align="center">
<img src="/images/blog/from-polling-to-interrupts/NVIC_ISER.png" alt="NVIC_ISER" width="600">
</p>

We set bit 6 of `NVIC_ISER0` to `1` to enable the interrupt (IRQ number 6). Now we are ready to handle interrupts. We'll see how to implement the interrupt handler.

## From interrupt request to exception return

The external interrupt/event controller consists of 23 lines, each capable of detecting configured signal transitions to generate event or interrupt requests. Each line can be independently configured to select the type (interrupt or event) and the corresponding trigger event (rising, falling, or both).

When the button is pressed, the configured signal transition is detected on the external interrupt line and an interrupt request is generated. The pending bit corresponding to the interrupt line is also set. 

The Nested Vectored Interrupt Controller (NVIC) manages interrupts according to their priority and enable state. It determines whether a pending interrupt can be taken by the processor, taking into account the priority of any exception currently being handled.

When the processor takes an exception, it pushes information about the current execution context onto the current stack (stacking). The resulting stack frame includes the return address, which identifies where execution should resume in the interrupted program. This value is restored to the `PC` at exception return, allowing the interrupted program to resume.

In parallel to the stacking operation, the processor performs a vector fetch that reads the exception handler start address from the vector table.

During exception entry, the processor writes a special `EXC_RETURN` value to the `LR` (link register). This value indicates which stack pointer was used for the stack frame and which processor mode the processor was in before the exception occurred.

When the processor accepts the interrupt, its NVIC automatically changes its state from pending to active.

Exception return occurs when the processor is in Handler mode and executes one instruction to load the `EXC_RETURN` value into the `PC`. The exception mechanism uses this value to restore the previously stacked context and resume execution where it was interrupted.

## Implementing the interrupt handler

Now we need to think how we want to handle any interrupt. The idea here is to toggle the signal on `PD12`. We can retrieve its value by reading the `GPIOD` output data register. We need the value from bit 12.

Once we have this value, we can check it against the value 1U << 12, which is `1` set on bit 12, everything else set to `0`. By performing a bitwise AND between the register value and this mask, we can determine whether bit 12 is set. If the values are equal, the LED is turned on, we need to clear it. To do this, we use bit 28 of the `BSRR` register (12 + 16). Otherwise, we need to turn it on by setting bit 12 of `BSRR`.

As the last step of the routine, we need to clear the pending flag by setting bit 0 of `EXTI_PR` to `1`, just as we did during the preparation phase in `main()`.

## The flow

If we need to have a recipe of the steps we need to take to configure our board, they are the following:

1. Enable the clock for `GPIOD`.
2. Configure `PD12` as an output using `GPIOD_MODER`.
3. Clear the output state of `PD12` to establish a known initial state.
4. Enable the clock for `GPIOA`.
5. Configure `PA0` as an input using `GPIOA_MODER`.
6. Enable the clock for SYSCFG.
7. Configure `SYSCFG_EXTICR1` to associate `PA0` with `EXTI0`.
8. Configure `EXTI0` to detect the rising edge.
9. Clear the pending bit in `EXTI_PR` and unmask `EXTI0` in the `EXTI_IMR`.
10. Enable `EXTI0` in the NVIC.
11. Implement the interrupt handler to clear the pending bit and toggle `PD12`.

We can think of what is happening as the diagram below shows us:

<div class="mermaid">
%%{init: {'theme': 'base', 'themeVariables': {
    'primaryColor': '#dbeafe',
    'primaryBorderColor': '#2563eb',
    'primaryTextColor': '#1e3a8a',
    'lineColor': '#64748b'
}}}%%
flowchart LR
    
    A["Physical Signal"] -- Signal --> B
    B["Interrupt detection"]  --> C
    C["Interrupt delivery"] --> D
    D["Interrupt handling"]
</div>


When we think about this project, we can start by imagining how a signal travels through the hardware and what happens at each stage.

We will press the USER button, generating a signal that is received through a physical GPIO pin. This brings us to the GPIO peripheral. The signal is then routed to an external interrupt line, where EXTI detects the configured transition and generates an interrupt request. The NVIC manages the request and signals the processor when the interrupt can be handled. The processor then executes the corresponding interrupt handler, which performs the required action. In our case, that action will be toggling the green LED.


<div class="mermaid">
%%{init: {'theme': 'base', 'themeVariables': {
    'primaryColor': '#dbeafe',
    'primaryBorderColor': '#2563eb',
    'primaryTextColor': '#1e3a8a',
    'lineColor': '#64748b'
}}}%%

flowchart TD
    subgraph config["Configuration"]
        direction LR
        A["<code><b>SYSCFG</b></code><br/>Maps <code>PA0</code> to <code>EXTI0</code>"] 
        B["<code><b>EXTI0</b></code><br/>Configured interrupt line"] 
        A ~~~  B
    end

    style config fill:#eff6ff,stroke:#2563eb,stroke-width:0px,color:#1e3a8a
</div>
    
<br>

<div class="mermaid">
%%{init: {'theme': 'base', 'themeVariables': {
    'primaryColor': '#dbeafe',
    'primaryBorderColor': '#2563eb',
    'primaryTextColor': '#1e3a8a',
    'lineColor': '#64748b'
}}}%%

flowchart TD
    subgraph mainGraph["<b>Signal and interrupt path</b>"]
        direction TD
        A["<b>USER button</b> - <code>PA0</code> <br/> Physical GPIO input"] -- GPIO signal --> B

        B["<b><code>EXTI0</code></b><br/>Detects the configured rising edge and generates an interrupt request"] -- Interrupt request --> C

        C["<code><b>NVIC</b></code><br/>Manages interrupt priority and enable state"] -- Interrupt accepted by processor --> D

        D["<code><b>EXTI0_IRQHandler()</b></code><br/>Interrupt service routine"] -- Toggle output --> E

        E["<b>Green LED - <code>PD12</code></b>"<br> Observable output]
        
        %% External input
        style A fill:none,stroke:#777,stroke-width:1.5px,stroke-dasharray:5 5

        %% ISR
        style D fill:#eee5fa,stroke:#8055aa,color:#49306b,stroke-width:1.5px

        %% Observable output
        style E fill:#d9f2df,stroke:#39834b,color:#205b30,stroke-width:1.5px
    end

    style mainGraph fill:none,stroke:none
</div>



# Implementation

After learning what parts of the hardware we'll be interacting with, we can start coding.

We can divide the task in clusters of related activities:

1. Prepare the hardware
    * Enable the clocks for the peripherals we are going to use
    * Configure the GPIOs
    * Map the source of the interrupt
    * Configure the trigger

2. Prepare the interrupt
    * Clear any previously set pending flag before enabling interrupt delivery

3. Allow interrupt delivery
    * Unmask `EXTI0` in `EXTI_IMR`, allowing the EXTI line to generate an interrupt request
    * Enable `EXTI0` in the NVIC, allowing the NVIC to signal the processor when the interrupt can be taken

4. Write the interrupt handler
    * Write the routine that should handle an interrupt
    * Clear the pending flag inside the handler so that subsequent interrupts can be detected

We will translate these into actual hardware actions.

## Enabling clocks and configuring GPIO modes

We are going to use two GPIO ports. As in the previous post, we will use port D, which controls the green LED. The new addition is port A, which handles the input `PA0` connected to the USER button.

We can start with these two lines.

```c
/* Enable clocks */
RCC->AHB1ENR |= (1U << 0);    /* GPIOA */
RCC->AHB1ENR |= (1U << 3);    /* GPIOD */
```

We also need to set `PD12` to output mode and set its initial state:

```c
/* Set PD12 to output mode */
GPIOD->MODER &= ~(3U << 24);   /* Clear bits 25:24 */
GPIOD->MODER |= (1U << 24);    /* Set bits 25:24 to 01 */

/* Set PD12 initial state */
GPIOD->BSRR = (1U << 28);    /* Reset PD12 */
```
Now we can turn our attention to the input. We also need to configure `PA0` as an input:

```c
/* Configure PA0 as input (b00) */
GPIOA->MODER &= ~(3U << 0);
```

## Mapping the button to EXTI and configuring the trigger

Enabling `PA0` as input does not automatically connect it to `EXTI0`. This mapping is configured through the SYSCFG peripheral, so we first need to enable its clock and then configure the appropriate register.

```c
/* Enable SYSCFG clock */
RCC->APB2ENR |= (1U << 14);             

/* Map PA0 to EXTI0 */
SYSCFG->EXTICR[0] &= ~(15U << 0);   /* Clear bits 3:0 (select GPIOA)  */
```

In this code, `EXTICR[0]` corresponds to `SYSCFG_EXTICR1`, and its first four bits select the GPIO port connected to `EXTI0`. The encoding for GPIO port A is `0b0000`, so clearing those four bits selects GPIOA and maps `PA0` to `EXTI0`.

Next, we configure the external interrupt line to detect a rising edge and ignore a falling edge:

```c
EXTI->RTSR |= (1U << 0);        /* Enable rising-edge detection for EXTI0 */
EXTI->FTSR &= ~(1U << 0);       /* Disable falling-edge detection for EXTI0 */
```

The GPIO-to-EXTI mapping and trigger configuration are now complete.

## Enable interrupt delivery

### Clear the pending flag

Before enabling interrupt delivery, we clear any pending flag that might have been set during the configuration process:

```c
EXTI->PR = (1U << 0);     /* Clear the pending flag for EXTI0 (write 1 to clear) */
```

### Enable the EXTI interrupt mask

Now we are ready to enable interrupt delivery. First, we unmask `EXTI0`, allowing it to generate interrupt requests. Then, we enable the corresponding interrupt in the Nested Vectored Interrupt Controller (NVIC), allowing it to be signaled to the processor.

```c
EXTI->IMR |= (1U << 0);    /* Unmask EXTI0 */

NVIC->ISER[0] = (1U << 6); /* Enable EXTI0 interrupt in the NVIC */
```

We use bit 6 because `EXTI0` has IRQ number 6 in the interrupt table. Since `NVIC->ISER[0]` controls interrupts 0 to 31, we use it to enable `EXTI0`.

We are ready to catch some interrupts!

## Some comments about the order

The order in which we perform these configuration steps is important. We should only  enable interrupt delivery once all the necessary configuration is in place.

For instance, an interrupt request could become pending before we have finished configuring the system. If we enable interrupt delivery at the wrong time, the processor might enter the handler before the system is ready to handle the interrupt. This is why we clear any pending flag before enabling interrupt delivery.

Although we present the handler implementation after the configuration steps, it is already part of the compiled firmware when the program executes. The important point is that the handler must be available before interrupt delivery is enabled.


## Writing the `EXTI0_IRQHandler()` routine

The interrupt handler we need to implement is `EXTI0_IRQHandler()`. I found its name in the startup assembly file `startup_stm32f407vgtx.s`, in the vector table `g_pfnVectors`. 

In the same assembly file I mentioned earlier, we find weak aliases that map each exception handler to `Default_Handler`. The file explains:

> *"Provide weak aliases for each Exception handler to the Default_Handler. As they are weak aliases, any function with the same name will override this definition."*

This means that if we don't provide our own implementation, the default handler will be used. By implementing a function with the same name, we override that default definition.

We implement the handler using the following function signature:

```c
void EXTI0_IRQHandler(void)
{
    /* Handler implementation */
}
```

The first step is to clear the pending flag:

```c
EXTI->PR = (1U << 0);
```

Once the pending flag has been cleared, another rising edge occurring while the handler is executing can set it again. The NVIC can then retain the pending interrupt request until the current handler finishes.

Then, we read the current state of the LED.

```c
uint32_t led_state = (GPIOD->ODR & (1U << 12));
```

To toggle the LED, we check its current state using an `if` statement:

```c
if (led_state == (1U << 12))
{
    GPIOD->BSRR = (1U << 28);       /* Reset PD12 */
}
else
{
    GPIOD->BSRR = (1U << 12);       /* Set PD12 */
}
```

That's it.

## Final adjustments

### Project configuration

As in the previous project, I had to add the files using the same structure as item "Finding the C structures" from the previous post. I also had to add the macro `STM32F407xx` to correctly select the board I'm using, and I had to copy the `system_stm32f4xx` files. 

### Complete implementation

The full code is the following.

```c
#include <stdint.h>
#include "stm32f4xx.h"

#if !defined(__SOFT_FP__) && defined(__ARM_FP)
  #warning "FPU is not initialized, but the project is compiling for an FPU. Please initialize the FPU before use."
#endif

void EXTI0_IRQHandler(void)
{
	/* 1. Clear the Pending register. */
	EXTI->PR = (1U << 0);
	
	/* 2. Reading the current output state of PD12 */
	uint32_t led_state = (GPIOD->ODR & (1U << 12));

   	/* 3. Toggle the green LED */
	if (led_state == (1U << 12))
	{
		GPIOD->BSRR = (1U << 28);       /* Reset PD12 */
	}
	else
	{
		GPIOD->BSRR = (1U << 12);       /* Set PD12 */
	}

	
}

int main(void)
{
	/* --- Preparing the hardware --- */
	/* 1. Enable clocks */
	RCC->APB2ENR |= (1U << 14);             /* SYSCFG */
	RCC->AHB1ENR |= (1U << 0);              /* GPIOA */
	RCC->AHB1ENR |= (1U << 3);              /* GPIOD */

	/* 2. GPIO configuration  */
	/* Set PD12 to output mode */
	GPIOD->MODER &= ~(3U << 24);            /* Clear bits 25:24 */
	GPIOD->MODER |= (1U << 24);             /* Set bits 25:24 to 01 */
	/* Set PD12 initial state */
	GPIOD->BSRR = (1U << 28);       		/* Reset PD12 using a single write */
	/* Configure PA0 as input (b00) */
	GPIOA->MODER &= ~(3U << 0);

	/* 3. Map PA0 to EXTI0 */
	SYSCFG->EXTICR[0] &= ~(15U << 0);       /* Clear bits 3:0 (select GPIOA) */

	/* 4. Trigger configuration (on line 0) */
	/* Catch the rising signal */
	EXTI->RTSR |= (1U << 0);               /* Enable rising-edge detection for EXTI0 */
	EXTI->FTSR &= ~(1U << 0);              /* Disable falling-edge detection for EXTI0 */

	/* --- Preparing the interrupt --- */
	/* 5. Clear the pending flag */
	EXTI->PR = (1U << 0);                  /* Clear the pending flag for EXTI0 (write 1 to clear) */

	/* --- Allow interrupt delivery --- */
	/* 6. Enable mechanism */
	EXTI->IMR |= (1U << 0);                /* Unmask EXTI0 */

	/* 7. Enable EXTI0 in the NVIC */
	NVIC->ISER[0] = (1U << 6);    

    /* Loop forever */
	for(;;);
}
```

### Building and testing

I was able to build the project and program the MCU's Flash memory with the resulting firmware. I tested it, and the code is working as intended.

# Summary & Conclusion

In this project, we worked with new peripherals and learned how to handle interrupts generated by a button. We explored the MCU's interrupt system, mapped a GPIO pin to an External Interrupt line, configured the interrupt trigger, and implemented an interrupt handler to respond to the button press.