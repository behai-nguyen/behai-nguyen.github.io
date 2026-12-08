---
layout: post
title: "Raspberry Pi 4B LinuxCNC: The Mesa 7I96S Frame Ground (FRAME GND)"

description: This article describes connecting the Mesa 7I96S frame ground (FRAME GND) to the Protective Earth (PE) distribution bar in my wooden controller box.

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
- Frame Ground
- FRAME GND
---

<em>
This article describes connecting the Mesa 7I96S frame ground (FRAME GND) to the Protective Earth (PE) distribution bar in my wooden controller box. 
</em>

<h3>
🐧 <a href="https://github.com/behai-nguyen/linuxcnc" title="Index of the Complete Series" target="_blank">Index of the Complete Series</a>.
</h3>

| ![171-feature-image.png](https://behainguyen.wordpress.com/wp-content/uploads/2026/12/171-feature-image.png) |
|:--:|
| *Raspberry Pi 4B LinuxCNC: The Mesa 7I96S Frame Ground (FRAME GND)* |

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

<a id="preface"></a>
❷ To better understand the grounding requirements when using four-core shielded  cables, 
as documented in 
<a href="https://behainguyen.wordpress.com/2026/12/06/raspberry-pi-4b-linuxcnc-using-four-core-shielded-cables-to-connect-cl57t-drivers-to-the-mesa-7i96s/" 
title="Raspberry Pi 4B LinuxCNC: Using Four-Core Shielded Cables to Connect CL57T Drivers to the Mesa 7I96S" 
target="_blank">this article</a>, I 
<a href="https://forum.linuxcnc.org/27-driver-boards/59432-how-to-wire-a-4-core-shielded-cable-drain-wire-for-clt57t-driver-to-mesa-7i96s/350994" 
title="How to wire a 4-core shielded cable drain wire for CLT57T driver to Mesa 7I96S" 
target="_blank">sought advice</a> on the LinuxCNC forum. In his reply, 
<a href="https://forum.linuxcnc.org/27-driver-boards/59432-how-to-wire-a-4-core-shielded-cable-drain-wire-for-clt57t-driver-to-mesa-7i96s/350994#350997" 
title="How to wire a 4-core shielded cable drain wire for CLT57T driver to Mesa 7I96S" 
target="_blank">Mr. RodW</a> pointed out:

> Near the Network connector, there is a mounting hole labelled FRAME GND. This also should be connected to the control box GND.
> Whilst it might be tempting to terminate them there, it would be better if each drive had its own path to frame ground. 

After reading that, I checked the <a href="http://www.mesanet.com/pdf/parallel/7i96sman.pdf" 
title="The Mesa 7I96S Manual" target="_blank">Mesa 7I96S manual</a>. On page 6, it states:

>FRAME GROUND
>
> The top left mounting hole (near the Ethernet jack) is the frame ground connection.
> This should be grounded to earth/frame ground for best ESD/EMI resistance.

I am pretty sure I had read this section several times before, but the information 
had not registered. I then searched Google for <code>7I96S Frame Ground</code> and 
found the following two posts: 

<ul>
<li style="margin-top:10px;">
<a href="https://forum.linuxcnc.org/27-driver-boards/52558-7i96s-frame-ground" 
title="7i96S Frame Ground" target="_blank">7i96S Frame Ground</a> — A LinuxCNC 
forum discussion. Mr. PCW suggested connecting <code>Frame Ground</code> to 
chassis ground. 
</li>
<li style="margin-top:10px;">
<a href="https://www.facebook.com/groups/465128047350433/posts/1093711904492041/" 
title="How to properly ground a Mesa 7i96 card" 
target="_blank">How to properly ground a Mesa 7i96 card</a> — An older Facebook post.
</li>
</ul>

<a id="impl"></a>
❸ My controller box is made of wood, so it does not have a metal chassis. I use a 
16-way 100 A distribution bar to collect and distribute all the Protective Earth 
(PE) conductors. In the
<a href="https://behainguyen.wordpress.com/2026/12/06/raspberry-pi-4b-linuxcnc-using-four-core-shielded-cables-to-connect-cl57t-drivers-to-the-mesa-7i96s/" 
title="Raspberry Pi 4B LinuxCNC: Using Four-Core Shielded Cables to Connect CL57T Drivers to the Mesa 7I96S" 
target="_blank">previous article</a>, I described connecting the drain wires from 
the stepper-driver cables to this PE distribution bar at the Mesa 7I96S end. 

💡 <strong>After checking the manual and seeking advice, I confirmed that I can connect 
the Mesa 7I96S <code>FRAME GND</code> to the same PE distribution bar.</strong> The 
<code>FRAME GND</code> mounting hole is shown in the photo below: 

![mesa-7i96s-frame-gnd.jpg](https://behainguyen.wordpress.com/wp-content/uploads/2026/12/mesa-7i96s-frame-gnd.jpg)

I made a short earth-coloured wire with a ring terminal at each end to connect 
the Mesa 7I96S <code>FRAME GND</code> to the PE distribution bar. This wire 
is shown in the photo below:

![171-01-7i96s-frame-gnd-cable.jpg](https://behainguyen.wordpress.com/wp-content/uploads/2026/12/171-01-7i96s-frame-gnd-cable.jpg)

The ring terminal makes direct contact with the copper surface around the Mesa 7I96S 
<code>FRAME GND</code> mounting hole. A plastic washer is placed on top  of the ring 
terminal. The ring terminal, washer and board are secured to the plastic stand using 
a 3 mm brass bolt.

💡 <strong>Please note that I tested the continuity</strong> between the PE distribution 
bar and the Mesa 7I96S <code>FRAME GND</code> connection. I connected one end of the wire 
to the PE distribution bar and placed one multimetre probe on the bar. I then positioned 
the ring terminal at the other end of the wire against the copper surface around the Mesa 
7I96S <code>FRAME GND</code> mounting hole and placed the other probe on the exposed copper 
surface. The multimetre gave a continuous beep. 

<a id="concluding-remarks"></a>
❹ I don't have an oscilloscope, so I cannot investigate or compare electrical noise before 
and after connecting the <code>FRAME GND</code>. I simply want to make this first build as 
good as I can. 

I have documented this in a separate article because, although I had read the manual, I 
found the subject difficult to understand as someone new to electronics. This article is 
a record for my future self, and hopefully somebody else will  find it informative, too. 

Thank you for reading. I hope you find this record of my learning process helpful when 
working on your own setups. Take care and stay safe! 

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