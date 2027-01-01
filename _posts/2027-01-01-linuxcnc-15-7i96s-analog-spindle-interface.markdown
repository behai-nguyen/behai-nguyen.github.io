---
layout: post
title: "Raspberry Pi 4B LinuxCNC: Initial Study of the Mesa 7I96S Analogue Spindle Interface"

description: I understand that, by applying an appropriate voltage across the Mesa 7I96S TB2's SPIN+ and SPIN- terminals, and enabling the spindle from LinuxCNC at a specific speed, the output voltage at the TB2's SPINOUT terminal is determined by the requested speed and the applied input voltage. This article describes the wiring and HAL configuration used to observe this behaviour in practice. 

tags:
- Raspberry
- 4B
- Pi4
- LinuxCNC
- Mesa 7I96S
- 7I96S
- Motion Control
- Closed-Loop
- CL57T
- Driver
- Nema 23
- Analog Spindle Interface
- Analog
- Analogue
- Spindle
---

<em>
I understand that, by applying an appropriate voltage across the Mesa 7I96S 
<code>TB2</code>'s <code>SPIN+</code> and <code>SPIN-</code> terminals, 
and enabling the spindle from LinuxCNC at a specific speed, the output 
voltage at the <code>TB2</code>'s <code>SPINOUT</code> terminal is 
determined by the requested speed and the applied input voltage.
</em>

<em>
This article describes the wiring and <code>HAL</code> configuration 
used to observe this behaviour in practice.
</em>

<h3>
🐧 <a href="https://github.com/behai-nguyen/linuxcnc" title="Index of the Complete Series" target="_blank">Index of the Complete Series</a>.
</h3>

| ![172-feature-image.png](https://behainguyen.wordpress.com/wp-content/uploads/2027/01/172-feature-image.png) |
|:--:|
| *Raspberry Pi 4B LinuxCNC: Initial Study of the Mesa 7I96S Analog Spindle Interface* |

<div style="background-color:yellow;width:100%;height:330px;margin-bottom:20px;">
    <div style="float:left;width:18%;height:100px;background-image:url('https://behainguyen.files.wordpress.com/2022/07/danger-2324940__340.png');background-repeat:no-repeat;background-position:center center;background-size:80px 80px;background-repeat:no-repeat">
    </div>

	<div style="float:right;width:82%;font-weight:bold;padding:10px 10px 0 0">
<p>
I am just an ordinary computer programmer and not trained in any of the electronic engineering disciplines. This LinuxCNC project is a learning process for me. This post is not meant to be a tutorial or instructional guide; it is my own documentation so I will not forget what I have learned.
</p>

<p>
I am not to be held responsible for any damages or injuries resulting from using the information presented in this post.
</p>
	</div>
</div>

<a id="mesa-7i96s"></a>
❶ The Mesa 
<a href="https://store.mesanet.com/index.php?route=product/product&product_id=374" 
title="7I96S STEP/IO Step & dir plus I/O card" 
target="_blank">7I96S STEP/IO Step & dir plus I/O card</a> 
I have is <code>Rev E</code>. This is its 
<a href="http://www.mesanet.com/pdf/parallel/7i96sman.pdf" 
title="The Mesa 7I96S Manual" target="_blank">PDF manual</a>. 

The Analogue Spindle Interface consists of four terminals on the <code>TB2</code> terminal block. 
They are: <code>SPIN+</code>, pin <code>24</code>; <code>SPINOUT</code>, pin <code>23</code>; 
<code>SPIN-</code>, pin <code>22</code>; and finally <code>NC</code>, pin <code>21</code> —  
which I understand means <code>No Connection</code>. <code>NC</code> is not used in this study. 
The locations of these terminals are  illustrated in the image below:

![mesa-7i96s_analog-spindle_pins.jpg](https://behainguyen.wordpress.com/wp-content/uploads/2027/01/mesa-7i96s_analog-spindle_pins.jpg)

On page 12 of the manual, the Analogue Spindle Interface is described as follows: 

> ANALOG SPINDLE INTERFACE
> 
> The 7I96S provides one analog output for spindle control. The analog output is a isolated potentiometer replacement type device. It functions like a potentiometer with SPINDLE+ being one end of the potentiometer, SPINDLE OUT being the wiper and SPINDLE- being the other end. The voltage on SPINDLE OUT can be set to any voltage between SPINDLE- and SPINDLE+. Polarity and voltage range must always be observed for proper operation. The voltage supplied between SPINDLE+ and SPINDLE- must be between 5 VDC an 20 VDC with SPINDLE+ always being more positive than SPINDLE-.
> 
> Because the analog output is isolated, bipolar output is possible, for example with SPINDLE+ connected to 5V and SPINDLE- connected to -5V, a +-5V analog output range is created. In this case the spindle PWM must be offset so that 50% of full scale is output when a 0V output is required. Note that if bipolar output is used, the output will be forced to SPINDLE- at startup.
> 
> The analog output is driven by a FPGA PWM output (normally PWM 0). Optimum PWM frequency is 10-20 KHz but frequencies from 5 KHz to 50 KHz are acceptable, lower frequencies will have higher output ripple and higher frequencies will have worse linearity.

<a id="references"></a>
❷ I have found the following YouTube video and LinuxCNC forum threads very informative. 
They are also among the reasons why I decided to carry out this study and write this 
article:

<ol>
<li style="margin-top:10px;">🎬 
<a href="https://www.youtube.com/watch?v=lBnwKjvy_EY" 
title="Getting started with Mesa 7i96s: Spindle - VFD analog output ? (speed and direction of rotation )" 
target="_blank">Getting started with Mesa 7i96s: Spindle - VFD analog output ? (speed and direction of rotation )</a>
</li>

<li style="margin-top:10px;">
<a href="https://forum.linuxcnc.org/27-driver-boards/53273-mesa-7i96s-analog-spindle" 
title="mesa 7i96s analog spindle" target="_blank">mesa 7i96s analog spindle</a>
</li>

<li style="margin-top:10px;">
<a href="https://forum.linuxcnc.org/9-installing-linuxcnc/52626-smoked-my-spindle-likely-my-fault" 
title="Smoked my spindle - likely my fault" target="_blank">Smoked my spindle - likely my fault</a>
</li>

<li style="margin-top:10px;">
<a href="https://forum.linuxcnc.org/27-driver-boards/48095-cannot-make-pwm-work-on-mesa-7i96s" 
title="Cannot make PWM work on MESA 7i96S" target="_blank">Cannot make PWM work on MESA 7i96S</a>
</li>
</ol>

If, like me, you are new to this subject, I strongly recommend watching or reading  
these resources carefully. I have gone through each of them several times. 

<a id="wiring"></a>
❸ I use a variable AC-to-DC bench power supply (PSU) for this study. The 
output voltage is set to 10 VDC. This is within the 5–20 VDC supply range 
specified in the Mesa manual. A 10 VDC supply is also convenient for this 
study, as it allows us to observe an output voltage within the commonly used 
0–10 V range for analogue spindle-speed control. The PSU's current-limit 
control is adjusted slightly. The wiring is simple, as illustrated in the 
diagram below:

![172-wiring.png](https://behainguyen.wordpress.com/wp-content/uploads/2027/01/172-wiring.png)

The PSU's red positive lead is fitted with a clip, which makes electrical 
contact with the wire coming from the <code>SPIN+</code> terminal. Likewise, 
the PSU's black negative lead is fitted with a clip, which makes electrical 
contact with the wire coming from the <code>SPIN-</code> terminal.

🐧 <strong>Please note that no spindle is connected or involved in this study.</strong>

💡 <strong>Please also note that</strong> the contactor discussed in 
<a href="https://behainguyen.wordpress.com/2025/07/01/raspberry-pi-4b-linuxcnc-wiring-the-mesa-7i96s-card-and-a-contactor-to-control-a-grinder-router-via-the-linuxcnc-application/" 
title="Raspberry Pi 4B LinuxCNC: Wiring the Mesa 7I96S Card and a Contactor to Control a Grinder/Router via the LinuxCNC Application" 
target="_blank">this article</a> is still in place, but its 
<a href="#custom-machine-hal-config">configuration</a> was commented out during this test.

<a id="hal-config"></a>
❹ Some basic <a href="https://linuxcnc.org/docs/html/hal/intro.html" 
title="HAL Introduction" target="_blank"><code>HAL</code></a> configuration 
is required to control an analogue spindle interface.

<a id="main-machine-hal-config"></a>
⓵ In the machine's main <code>.hal</code> file, I added the following 
minimal configuration lines:

```text
# ---sets standard PWM mode for the analog circuit---
setp hm2_7i96s.0.pwmgen.00.output-type 1

# --- sets the RPM corresponding to 100% duty cycle / full 10.0 VDC --- 
# --- with this setting, S25000 corresponds to 10 VDC --- 
setp hm2_7i96s.0.pwmgen.00.scale 25000

# --- sends the absolute commanded RPM to the PWM generator --- 
net spindle-vel-cmd-rpm-abs <=  spindle.0.speed-out-abs
net spindle-vel-cmd-rpm-abs => hm2_7i96s.0.pwmgen.00.value

# --- enables the output when the spindle is commanded on (M3 or M4) --- 
net spindle-on <= spindle.0.on
net spindle-on => hm2_7i96s.0.pwmgen.00.enable
```

<a id="custom-machine-hal-config"></a>
⓶ In the machine's <code>custom.hal</code> file, I had to comment 
out the following two configuration lines:

```text
# Contactor.
# net router-enable    <=   spindle.0.on
# net router-enable    =>   hm2_7i96s.0.ssr.00.out-00
```

Please note that this contactor configuration was added in 
<a href="https://behainguyen.wordpress.com/2025/07/01/raspberry-pi-4b-linuxcnc-wiring-the-mesa-7i96s-card-and-a-contactor-to-control-a-grinder-router-via-the-linuxcnc-application/#hal-config" 
title="Raspberry Pi 4B LinuxCNC: Wiring the Mesa 7I96S Card and a Contactor to Control a Grinder/Router via the LinuxCNC Application" 
target="_blank">this article</a>. 

💡 Please also note that we could use the 
<a href="https://linuxcnc.org/docs/html/config/pncconf.html#_spindle_configuration"
title="PnCconf Mesa Configuration Wizard" target="_blank"><code>PnCconf</code></a> 
configuration wizard to configure the spindle. We do not have to do this manually. 

<a id="voltage-measuring"></a>
❺ Measuring the output voltage at the <code>TB2</code>'s <code>SPINOUT</code> 
terminal is fairly straightforward. 

🙏 To make the measurement easier, I connect another wire to the 
<code>SPINOUT</code> terminal and clip the other end of this wire to the 
multimetre's positive (red) probe, ensuring that they make good electrical 
contact. This saves us from having to hold the positive probe against the 
<code>SPINOUT</code> terminal throughout the measurements.

Measuring the voltage is now simple: just place the multimetre's black 
(negative) probe on the <code>SPIN-</code> terminal. However, since this 
terminal is connected to the PSU's negative terminal 
<a href="#wiring">as discussed earlier</a>, we can also place the black probe 
on the PSU's negative alligator clip. This is much easier.

💡 We use the <a href="https://linuxcnc.org/docs/html/gui/axis.html#_mdi" 
title="AXIS GUI | MDI" target="_blank">AXIS GUI MDI</a> to command the 
spindle on at a specific speed from LinuxCNC using the <code>M3 S-Word</code> 
command, and to stop it using the <code>M5</code> command.

With everything in place, I power on the Mesa 7I96S and turn on the PSU.  
I then launch the target LinuxCNC machine and start it: 

<ol>
<li style="margin-top:10px;">
Without issuing an <code>M3</code> command, the measured voltage between 
<code>SPINOUT</code> and <code>SPIN-</code> (hereafter referred to as 
<code>the voltage</code>) is <strong>0 VDC</strong>. 
</li>

<li style="margin-top:10px;">
I command the spindle to run at maximum speed using <code>M3 S25000</code>.  
<code>the voltage</code> measures <strong>9.9 VDC</strong>. 
</li>

<li style="margin-top:10px;">
I stop the spindle using <code>M5</code>. As expected, <code>the voltage</code>  
drops to <strong>0 VDC</strong>. 
</li>

<li style="margin-top:10px;">
I command the spindle to run at half of its maximum speed using <code>M3 S12500</code>. 
<code>the voltage</code> drops to approximately 50% of the maximum output voltage, 
measuring <strong>4.9 VDC</strong>. 
</li>

<li style="margin-top:10px;">
I stop the spindle using <code>M5</code>. As expected, <code>the voltage</code>  
drops to <strong>0 VDC</strong>. 
</li>

<li style="margin-top:10px;">
I command the spindle to run at a quarter of its maximum speed using <code>M3 S6250</code>. 
<code>the voltage</code> drops to approximately 25% of the maximum output voltage, measuring 
<strong>2.49 VDC</strong>.
</li>

<li style="margin-top:10px;">
I stop the spindle using <code>M5</code>. As before, <code>the voltage</code> drops to 
<strong>0 VDC</strong>. 
</li>
</ol>

There are several factors that might contribute to the slight differences between the 
measured and expected voltages. For example, the maximum  measurement is <strong>9.9 VDC</strong> 
rather than <strong>10.0 VDC</strong>, and the other measurements show similar small differences. 
For the purpose of this study, these results are acceptable. <strong>They demonstrate that the 
spindle-speed command is being translated into the expected analogue output voltage.</strong> 

<a id="voltage-rpm"></a>
❻ I understand that the relationship between the analogue input voltage and spindle speed depends on the spindle and its controller. For example, some spindle controllers may be configured so that an input voltage of <strong>0 VDC</strong> corresponds to the spindle's minimum operating speed, rather than <strong>0 RPM</strong>. In such a configuration, <strong>0 VDC</strong> could correspond to <strong>4,000 RPM</strong> while the spindle is enabled. However, this does not necessarily mean that issuing the <code>M5</code> command merely reduces the spindle to <strong>4,000 RPM</strong>. The actual stopping behaviour depends on how the spindle controller handles the stop or disable command.

For illustration, assuming a spindle controller is configured with a minimum speed of <strong>4,000 RPM</strong> at <strong>0 VDC</strong> and a maximum speed of <strong>25,000 RPM</strong> at <strong>10 VDC</strong>, with a linear relationship between the input voltage and spindle speed, the expected values are listed in the table below. These values apply while the spindle is enabled:

| **Voltage** | **Expected spindle speed** |
|---|---|
| 0 V | 4,000 RPM |
| 1 V | 6,100 RPM |
| 2 V | 8,200 RPM |
| 3 V | 10,300 RPM |
| 4 V | 12,400 RPM |
| 5 V | 14,500 RPM |
| 6 V | 16,600 RPM |
| 7 V | 18,700 RPM |
| 8 V | 20,800 RPM |
| 9 V | 22,900 RPM |
| 10 V | 25,000 RPM |

<a id="concluding-remarks"></a>
❼ It has been a fruitful exercise. I now have a better understanding of the Mesa 
7I96S Analogue Spindle Interface. I find it very interesting that we can carry out 
this kind of exercise without having a spindle connected. Before this, I thought 
it was impossible. 

Again, this article is a record of my learning process, primarily for my future reference. 
I do hope somebody else will find it informative, but please remember that it is not intended 
to be a tutorial. 

Thank you for reading. I hope you find this record helpful when working on your own setups. 
Take care and stay safe!

✿✿✿

Feature image source:

<ul>
<li>
<a href="https://www.instructables.com/Easy-Raspberry-Pi-Based-ScreensaverSlideshow-for-E/" target="_blank">https://www.instructables.com/Easy-Raspberry-Pi-Based-ScreensaverSlideshow-for-E/</a>
</li>
<li>
<a href="https://store.mesanet.com/index.php?route=product/product&product_id=374" target="_blank">https://store.mesanet.com/index.php?route=product/product&product_id=374</a>
</li>
<li>
<a href="https://forum.linuxcnc.org/show-your-stuff/32672-linuxcnc-logo?start=20#gallery-6" target="_blank">https://forum.linuxcnc.org/show-your-stuff/32672-linuxcnc-logo?start=20#gallery-6</a>
</li>
</ul>

<h3>
🐧 <a href="https://github.com/behai-nguyen/linuxcnc" title="Index of the Complete Series" target="_blank">Index of the Complete Series</a>.
</h3>