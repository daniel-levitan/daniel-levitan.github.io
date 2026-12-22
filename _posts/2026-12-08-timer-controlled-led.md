---
layout: post
title: Controlling an LED with a Hardware Timer on STM32
description: "Exploring hardware timers on the STM32F407, from timer clocks and prescalers to periodic update events and interrupts."
---

# Introduction and objective

## Introduction

Once again, we build on the previous projects and explore more of the MCU's peripherals and mechanisms. This time, instead of generating an interrupt manually, we will use a hardware timer to generate an event, which the processor will then handle.

We will learn how to rely on hardware to handle timing and waiting periods, rather than implementing them in software.

## Objective

The goal of this project is to configure a hardware timer to generate periodic update events and use these events to control an LED. We will explore two ways of handling these events: polling the timer's status flag and using interrupts to notify the processor, allowing an interrupt service routine to handle them.

The diagram below illustrates the basic mechanism, the hardware clock drives the timer counter, which generates an update event when the configured counting period expires. The processor detects this event and responds by toggling the LED.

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
    A("<b>Update event</b>") -->  B   
    B("<b>Processor handles event</b>") --> C
    C("<b>Toggle LED</b>")
    linkStyle default stroke:#64748b
</div>

As we can see, the path is similar to that one from the previous project, the difference here is that the event is generated automatically by hardware once we establish its parameters.

# Understanding the relevant hardware

The two main hardware components involved in this project are clocks and timers. Clocks generate a steady pulse that is used to synchronize the system.

Clocks are also used as the input source for circuits that implement timers. These circuits count events and notify us when they reach a desired count.

## Clocks

Synchronous digital circuits depend on clocks to synchronize their operations. As stated in our first post in this series, a clock provides a timing reference that allows the board components to coordinate their operations.

In particular, there is a clock called the system clock (`SYSCLK`) that can use three different clock sources:

* An HSI oscillator clock
* An HSE oscillator clock
* The main PLL (PLL) clock

The MCU also provides two low-speed clock sources, which are used by specific peripherals:

* A 32 kHz low-speed internal RC (LSI RC) 
* A 32.768 kHz low-speed external crystal (LSE crystal) 

For this specific board, "the HSI clock signal is generated from an internal 16 MHz RC oscillator and can be used directly as the system clock".

I chose HSI for this project because it provides a frequency I know with certainty: 16 MHz. This gives us a known starting point for our calculations and allows us to focus on understanding timer configuration without having to introduce additional clock setup.

The system clock, however, is not necessarily the frequency used by every peripheral. The MCU provides hardware circuits called prescalers that allow us to divide the clock frequency supplied to the AHB, APB1 (low-speed), and APB2 (high-speed) domains. As shown in the figure below, these prescalers let us configure the clock frequency for each domain, from which the connected peripherals derive their clocks.

<p align="center">
<img src="/images/blog/timer-controlled-led/clock_tree_detailed.png" alt="Clocks" width="600">
</p>

The figure below shows a section of the clock tree in more detail.

Prescalers are used to divide the frequencies of the clocks. Let's start saying the system clock (SYSCLK) has HSI frequency, that in this circuit is 16 MHz.

We can adjust some parameters in software to generate specific frequencies that we can then use elsewhere.

We can also generate higher frequencies using the RCC's PLL (Phase-Locked Loop). Although we won't use it in this project, it's worth knowing that the clock frequency can be adjusted both downwards and upwards.

The timer clock frequencies are automatically configured by hardware. The [Reference Manual (RM0090)](https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), section 7.2 "Clocks", on page 218:

> 1. If the APB prescaler is 1, the timer clock frequency is the same as that of the APB domain to which the timer is connected.
> 2. Otherwise, it is twice (×2) the frequency of that APB domain.

There are some relationships that we can learn from the clock tree. Starting with the relationship between the AHB clock (HCLK), the system clock and AHB prescaler (HPRE):

$$
HCLK = \frac{SYSCLK}{HPRE}
$$

If we set the AHB prescaler to 1, the frequency is not divided, and the resulting AHB clock frequency is equal to SYSCLK.

The second important relationship is between the APB1 peripheral clock (PCLK1), the AHB clock (HCLK) and the APB1 prescaler (PPRE1):

$$
PCLK1 = \frac{HCLK}{PPRE1}
$$

And finally, we get the input clock for the timer we are interested in, called TIM6:

$$
TIM6CLK = 
\begin{cases} 
  PCLK1 & \text{if } PPRE1 = 1 \\
  2 \times PCLK1 & \text{if } PPRE1 > 1
\end{cases}
$$ 

To keep things simple, we choose not to divide either frequency, using a value of 1 for both HPRE and PPRE1. This means that TIM6CLK has the same frequency as its input, 16 MHz.

There is much more to learn about clocks, but this is just a simple introduction. I don't want to cloud it with a more thorough description.

## Timers

A timer is a circuit that counts for us. In digital circuits, timers can count rising or falling edges. There are three important registers that control a timer:

* Counter register (`TIMx_CNT`): Holds the current counter value.
* Prescaler register (`TIMx_PSC`): Allows us to divide the counter's input clock frequency by a factor between 1 and 65,536.
* Auto-reload register (`TIMx_ARR`): Holds the value at which the timer counter is reloaded. Depending on the counting direction, this is the value the counter counts up to or down from.

<p align="center">
<img src="/images/blog/timer-controlled-led/basic_timer.png" alt="Basic timer mechanism" width="600">
</p>

The timer works as follows. We set a value in `ARR`, which, as mentioned earlier, holds the target value that the counter counts up to. The counter starts at 0 and increments by 1 on each clock event until it reaches the value in `ARR` (counting from 0 to `ARR` gives us `ARR + 1` counts). An update event is then generated, and the counter starts a new cycle.

If the input clock were connected directly to the timer counter, each rising edge would increment the counter, and its value would be compared with `ARR`.

When the prescaler (`PSC`) is used, the input clock frequency is divided before it reaches the counter. Let's say our input frequency is 16 MHz and `PSC` is 3. The resulting counter clock frequency is 4 MHz, calculated as ($ 16 \text{ MHz} / (PSC + 1)$).

So the formula we use for the prescaler is:

$$ 
f_{CNT} = \frac{f_{TIM}}{PSC + 1} 
$$

For `ARR`, we have something similar. We set its value and the counter counts from 0 to `ARR`, giving us a total of `ARR + 1` counts.

The formula for the update frequency is:

$$
f_{update} = \frac{f_{CNT}}{ARR + 1}
$$

Combining these two formulas, we get:

$$
f_{update} = \frac{f_{TIM}}{(PSC + 1)(ARR + 1)}
$$

The STM32F407 MCU has several timers that can be grouped into categories:

* TIM6/7: Basic timers.
* TIM1/8: Advanced timers for pulse-width modulation (PWM) and motor control.
* TIM2–5: Full-featured general-purpose timers.
* TIM9–14: Smaller, more limited general-purpose timers.

The image below shows the available timers and the bus to which each one is connected.

<p align="center">
<img src="/images/blog/timer-controlled-led/timers.png" alt="Timers" width="600">
</p>

For this project, we need a basic timer to generate periodic events. We don't need anything more sophisticated, so I chose the basic timer TIM6. (I initially programmed the board using TIM2, but noticed that it required more configuration than a basic timer, so I switched to TIM6.)

In the first subsection, Clocks, we discussed the clock relationships and their prescalers. Now we can build on that, recalling that we configured the prescalers not to divide the clock frequency. Therefore, the input frequency remains 16 MHz.

We now  want to achieve:

$$ 
(PSC + 1) (ARR + 1) = 8,000,000 
$$

So, if we set `PSC` to 999 and `ARR` to 7999, we get:

$$
f_{update} = \frac{16,000,000}{1,000 \times 8,000} = 2 \text{ Hz} 
$$

Therefore:

$$
T = \frac{1}{f_{update}} = 0.5 \text{ s}
$$

Since we toggle the LED on every update event, its state changes twice per second. Therefore, a complete ON-OFF cycle takes one second, resulting in a blinking frequency of 1 Hz.

# Understanding how the hardware mechanisms work together

A timer generates an update event when its counter reaches the auto-reload value. Once generated, this event can be handled in two ways. We can either poll the timer's status flag to detect it, or use an interrupt to notify the processor.

## Generating the update event

The event generation is common for both approaches that deal with them. We can see in the diagram below how an event is generated:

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
    A("<b>Timer input clock</b><br/>TIM6CLK = 16 MHz") -->  B   
    B("<b>Prescaler</b><br/>PSC = 999") --> C
    C("<b>Counter</b><br/>16 kHz") --> D
    D("<b>Auto-reload</b><br/>ARR = 7999") --> E
    E("<b>Update event</b><br/>every 0.5 seconds")
    linkStyle default stroke:#64748b

    %% Observable output
    style E fill:#d9f2df,stroke:#39834b,color:#205b30,stroke-width:1.5px
</div>


## Handling the update event

There are two possible ways we can handle the events generated by the counter, the first is to repeatedly check the timer's status flag, this is a "busy" wait. The second is the timer requesting an interrupt, triggering the processor to execute the corresponding handler. 

Below we can see how a polling mechanism works:

<p align="center">
<img src="/images/blog/timer-controlled-led/polling_events.png" alt="Polling mechanism" width="250">
</p>

<!-- I have a flowchart with 3 elements. The top is a rectangle with the "Start" label, then I have a diamond decision, to the right there is an arrow with label "Flag not activated", downwards there is an arrow with the label "Flag activated". The third box has the label "Call event handler" -->

We can execute other tasks inside this loop, but if the program needs to wait for an event before proceeding, it must continuously poll the timer's status flag until the condition is met.

Now, let's check the interrupt mechanism.

<p align="center">
<img src="/images/blog/timer-controlled-led/interrupt_mechanism.png" alt="Interrupt mechanism" width="350">
</p>

<!-- I have a flowchart with 3 main elements running from top down. The first is a rectangle with label "Start", the second is a rectangle with label "Main tasks", and the third is a rectangle called "End". From the second rectangle, "Main tasks", an arrow called interrupt leaves it and reaches a fourth rectangle, in its side, labeled "Interrupt Handler". From this same rectangle and arrow returns to the "Main tasks". -->

In this diagram, the program is executing its main tasks when a hardware interrupt occurs. The processor temporarily suspends these tasks and transfers control to the interrupt handler, which handles the interrupt. Once the handler finishes, control returns to the main program, which resumes execution from where it was interrupted.

# Implementation

When configuring the hardware we handle four main areas:

Enabling the clock for the peripherals we are going to use, configuring the ports through which we will activate the LED, configuring the timer, and configuring the way we are going to treat the event generated when the timer counts the amount of time we want it to count.

## Enabling peripheral clocks

We will use the same green LED from the previous two projects. This time, however, we will also use the red LED, connected to pin 14. Both LEDs are connected to GPIO port D. We therefore need to enable the clock for GPIOD and configure pins 12 and 14 as outputs.

We recall that the RCC register is responsible for enabling the clocks of peripherals connected to the AHB1 bus. That is the case for GPIOD.

Similarly, we need to enable the clocks for peripherals connected to the APB1 bus, which is the case for timer 6 (TIM6)`. So this is the first thing we do:

```c
RCC->AHB1ENR |= (1U << 3);              /* GPIOD */
RCC->APB1ENR |= (1U << 4);              /* TIM6 */
```

## Configuring GPIO

We need to configure both `PD12` and `PD14` as outputs. The red LED indicates that the system clock source is not the expected HSI clock. If this happens, the program stops execution.


```c
/* Set PD12 to output mode */
GPIOD->MODER &= ~(3U << 24);            /* Clear bits 25:24 */
GPIOD->MODER |= (1U << 24);             /* Set bits 25:24 to 01 */
/* Set PD12 initial state */
GPIOD->BSRR = (1U << 28);               /* Reset PD12 using a single write */

/* Set PD14 to output mode */
GPIOD->MODER &= ~(3U << 28);            /* Clear bits 29:28 */
GPIOD->MODER |= (1U << 28);             /* Set bits 29:28 to 01 */
/* Set PD14 initial state */
GPIOD->BSRR = (1U << 30);               /* Reset PD14 using a single write */
```

The pin 14 of `GPIOD` is responsible for the red LED. We will use it to indicate a problem in the clock configuration if the system is not configured as expected. 

## Configuring the clock tree

After enabling the peripheral clocks and configuring GPIO port D, we turn our attention to the clock tree that supplies the timer. First, however, we check that the system clock source is the one we expect, HSI.

```c
uint32_t clock_source = RCC->CFGR & (3U << 2);   /* Get the source origin */
clock_source >>= 2;                              /* Shifting left to make
                                                    the comparison easier */

if (clock_source != 0)              /* If HSI is not the clock source */
{
    GPIOD->BSRR = (1U << 14);       /* Set PD14 */
    for (;;);                       /* Don't continue, stop right here */
}
```

Here we read the clock source from the RCC clock configuration register (`RCC_CFGR`). In section 7.3.3 of the Reference Manual, "RCC clock configuration register (`RCC_CFGR`)", on page 229, we find the following:

<p align="center">
<img src="/images/blog/timer-controlled-led/SWS.png" alt="Clock Configuration" width="600">
</p>

From the image we know that `00` corresponds to the HSI clock. If the value read from the register is not `0`, we know that we have the wrong clock source configured. 

We then configure the prescalers for the AHB and APB1 buses. In the same section, 7.3.3, "RCC clock configuration register (`RCC_CFGR`)", we find:

<p align="center">
<img src="/images/blog/timer-controlled-led/HPRE.png" alt="AHB prescaler" width="600">
</p>

This field configures the AHB prescaler, `HPRE`. We also find the following:

<p align="center">
<img src="/images/blog/timer-controlled-led/PPRE1.png" alt="APB1 prescaler" width="600">
</p>

This field configures the APB1 prescaler, `PPRE1`. We set both prescalers so that they do not divide the clock, using the values `0xxx` and `0xx`, respectively.


```c
RCC->CFGR &= ~(8U << 4);   /* Setting HPRE (AHB prescaler) to 0xxx. System clock not divided. */
RCC->CFGR &= ~(4U << 10);  /* Setting PPRE1 (APB1 prescaler) to 0xx. APB1 clock not divided. */
```

## Configuring TIM6

The next step is to clear the counter (`CNT`), set the prescaler (`PSC`) that determines the counter clock frequency, and set the auto-reload value (`ARR`). Each of these registers has a corresponding member in the TIM6 structure.

```c
TIM6->CNT = 0U;              /* Cleaning the counter count */
TIM6->PSC = 999U;            /* Prescale is 1000. 16,000,000 / 1000 = 16,000 */
TIM6->ARR = 7999U;           /* 16,000 / 8,000 = 2 Hz, or T = 1/2 sec */
```

The last step is to force an update of the registers we just configured by setting the update generation bit (`UG`) in the event generation register (`TIM6_EGR`), as shown in the figure below.

<p align="center">
<img src="/images/blog/timer-controlled-led/UG.png" alt="Update Generation" width="600">
</p>

```c
TIM6->EGR = (1U << 0);       /* Set Update Generation. Re-initialize the counter 
                                and generates an update of the registers. */
```

We are almost ready to start the counter. Before that, we need to clear the update interrupt flag (`UIF`) in the status register (`TIM6_SR`).

<p align="center">
<img src="/images/blog/timer-controlled-led/UIF.png" alt="Update interrupt flag" width="600">
</p>

We also need to enable the counter by setting the `CEN` bit in the control register 1 (`TIM6_CR1`).

<p align="center">
<img src="/images/blog/timer-controlled-led/CEN.png" alt="Counter Enable" width="200">
</p>

The result in code is seen below:

```c
TIM6->SR &= ~(1U << 0);      /* Clear the interrupt flag */

TIM6->CR1 |= (1U << 0);      /* CEN is enabled, set to 1 */
```

Let's now look at the two approaches to handling the events generated by the timer.

## Polling

For polling, we can check whether an event has occurred by repeatedly checking the update interrupt flag (`UIF`). This is the same flag we cleared when preparing the hardware for the timer.

```c
/* Loop forever */
for(;;)
{
    if (TIM6->SR & (1U << 0)) /* The event occurred */
    {
        handle_event();
    }
}
```

When we detect that this flag is set, we call an event handler. This handler clears the interrupt flag, checks the current state of the LED, and toggles it.

```c
void handle_event(void)
{
	/* 1. Clear the flag */
	TIM6->SR &= ~(1U << 0);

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
```

## Interrupt-driven approach

In this approach, we need to enable the interrupt at two levels. First, we enable the update interrupt in TIM6, allowing the timer to generate an interrupt request when an update event occurs. Then, we enable the corresponding entry in the NVIC (Nested Vectored Interrupt Controller), which manages interrupt requests and allows them to reach the processor.

We then write an interrupt handler that does the same thing as the handler in the polling implementation.

```c
void TIM6_DAC_IRQHandler(void)
{
	/* 1. Clear the flag */
	TIM6->SR &= ~(1U << 0);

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
```

# The complete implementation

We can see both complete implementations below:

## Polling

```c
#include <stdint.h>
#include "stm32f4xx.h"

#if !defined(__SOFT_FP__) && defined(__ARM_FP)
  #warning "FPU is not initialized, but the project is compiling for an FPU. Please initialize the FPU before use."
#endif

void handle_event(void)
{
	/* 1. Clear the flag */
	TIM6->SR &= ~(1U << 0);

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
	/* 1. Enable clocks */
	RCC->AHB1ENR |= (1U << 3);              /* GPIOD */
	RCC->APB1ENR |= (1U << 4);              /* TIM6 */

	/* 2. GPIO configuration  */
	/* Set PD12 to output mode */
	GPIOD->MODER &= ~(3U << 24);            /* Clear bits 25:24 */
	GPIOD->MODER |= (1U << 24);             /* Set bits 25:24 to 01 */
	/* Set PD12 initial state */
	GPIOD->BSRR = (1U << 28);               /* Reset PD12 using a single write */

	/* Set PD14 to output mode */
	GPIOD->MODER &= ~(3U << 28);            /* Clear bits 29:28 */
	GPIOD->MODER |= (1U << 28);             /* Set bits 29:28 to 01 */
	/* Set PD14 initial state */
	GPIOD->BSRR = (1U << 30);               /* Reset PD14 using a single write */

	/* 3. Timer configuration */
	uint32_t clock_source = RCC->CFGR & (3U << 2);   /* Get the source origin */
	clock_source >>= 2;                              /* Shifting to make the comparison easier */

	if (clock_source != 0)	            	/* If HSI is not the clock source */
	{
		GPIOD->BSRR = (1U << 14);       	/* Set PD14 */
		for (;;);                       	/* Don't continue, stop right here*/
	}

	RCC->CFGR &= ~(8U << 4);   /* Setting HPRE (AHB prescaler) to 0xxx. System clock not divided. */
	RCC->CFGR &= ~(4U << 10);  /* Setting PPRE1 (APB1 prescaler) to 0xx. AHB clock not divided. */

	TIM6->CNT = 0U;                         /* Cleaning the counter count */
	TIM6->PSC = 999U;                       /* Prescale is 1000. 16,000,000 / 1000 = 16,000 */
	TIM6->ARR = 7999U;                      /* 16,000 / 8,000 = 2 Hz, or T = 1/2 sec */

	TIM6->EGR = (1U << 0);                  /* Set Update Generation. */
	                                        /* Re-initialize the counter and generates an */
	                                        /* update of the registers. */

	TIM6->SR &= ~(1U << 0);                 /* Clear the interrupt flag */

	TIM6->CR1 |= (1U << 0);                 /* CEN is enabled, set to 1 */

	/* Loop forever */
	for(;;)
	{
		if (TIM6->SR & (1U << 0)) /* The event occurred */
		{
			handle_event();
		}
	}
}
```

## Interrupt

If we want to handle this exercise using interrupts, we need to change the last part of the code. We must enable the update interrupt and the corresponding NVIC entry.

The update interrupt enable bit in the DMA/interrupt enable register must be set, as described in section 20.4.3 of the Reference Manual, "TIM6 and TIM7 DMA/Interrupt enable register (`TIMx_DIER`)".

<p align="center">
<img src="/images/blog/timer-controlled-led/UIE.png" alt="Update interrupt enable" width="300">
</p>

The corresponding NVIC entry is shown here.

<p align="center">
<img src="/images/blog/timer-controlled-led/TIM6_DAC_interrupt.png" alt="TIM6 NVIC" width="600">
</p>

The final section of the code is shown below.

```c
/* 4. Enable interrupt */
	TIM6->SR &= ~(1U << 0);             /* Clear the interrupt */

	TIM6->DIER |= (1U << 0);            /* Enable update interrupt */

	NVIC->ISER[1] = (1U << 22);         /* Enable NVIC entry. 54 mod 32 is 22 */

	TIM6->CR1 |= (1U << 0);             /* CEN is enabled, set to 1. Start the timer. */
```

As we can see, both levels must be enabled: the peripheral must generate the interrupt request, and the NVIC must allow it to reach the processor.

The complete code is shown below.

```c
#include <stdint.h>
#include "stm32f4xx.h"

#if !defined(__SOFT_FP__) && defined(__ARM_FP)
  #warning "FPU is not initialized, but the project is compiling for an FPU. Please initialize the FPU before use."
#endif

void TIM6_DAC_IRQHandler(void)
{
	/* 1. Clear the flag */
	TIM6->SR &= ~(1U << 0);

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
	/* 1. Enable clocks */
	RCC->AHB1ENR |= (1U << 3);              /* GPIOD */
	RCC->APB1ENR |= (1U << 4);              /* TIM6 */

	/* 2. GPIO configuration  */
	/* Set PD12 to output mode */
	GPIOD->MODER &= ~(3U << 24);            /* Clear bits 25:24 */
	GPIOD->MODER |= (1U << 24);             /* Set bits 25:24 to 01 */
	/* Set PD12 initial state */
	GPIOD->BSRR = (1U << 28);               /* Reset PD12 using a single write */

	/* Set PD14 to output mode */
	GPIOD->MODER &= ~(3U << 28);            /* Clear bits 29:28 */
	GPIOD->MODER |= (1U << 28);             /* Set bits 29:28 to 01 */
	/* Set PD14 initial state */
	GPIOD->BSRR = (1U << 30);               /* Reset PD14 using a single write */

	/* 3. Timer configuration */
	uint32_t clock_source = RCC->CFGR & (3U << 2);   /* Get the source origin */
	clock_source >>= 2;                              /* Shifting to make the comparison easier */

	if (clock_source != 0)  			/* If HSI is not the clock source */
	{
		GPIOD->BSRR = (1U << 14);       	/* Set PD14 */
		for (;;);                       	/* Don't continue, stop right here */
	}


	RCC->CFGR &= ~(8U << 4);   /* Setting HPRE (AHB prescaler) to 0xxx. System clock not divided. */
	RCC->CFGR &= ~(4U << 10);  /* Setting PPRE1 (APB1 prescaler) to 0xx. AHB clock not divided. */

	TIM6->CNT = 0U;                     /* Cleaning the counter count */
	TIM6->PSC = 999U;                   /* Prescale is 1000. 16,000,000 / 1000 = 16,000 */
	TIM6->ARR = 7999U;                  /* 16,000 / 8,000 = 2 Hz, or T = 1/2 sec */

	TIM6->EGR = (1U << 0);              /* Set Update Generation. */
                                		/* Re-initialize the counter and generates an */
                                    	/* update of the registers. */

	/* 4. Enable interrupt */
	TIM6->SR &= ~(1U << 0);             /* Clear the interrupt */

	TIM6->DIER |= (1U << 0);            /* Enable update interrupt */

	NVIC->ISER[1] = (1U << 22);         /* Enable NVIC entry. 54 mod 32 is 22 */

	TIM6->CR1 |= (1U << 0);             /* CEN is enabled, set to 1. Start the timer. */

	/* Loop forever */
	for(;;);
}
```

## Building and testing

I've built both implementations and both successfully work. The green LED blinks as expected and in none of them I got the "error" red LED to turn on. 


# Summary and conclusion

In this project, we learned how to configure and use a hardware timer to generate periodic update events. We explored two ways of handling these events, polling the timer's status flag and using interrupts to notify the processor. We also saw how the prescaler and auto-reload values determine the timer's counting frequency and update period. This provides a foundation for working with other hardware peripherals and handling events generated by the microcontroller.
