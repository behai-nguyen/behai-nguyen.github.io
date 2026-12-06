---
layout: post
title: "Raspberry Pi 4B LinuxCNC: Using Four-Core Shielded Cables to Connect CL57T Drivers to the Mesa 7I96S"

description: This article describes using four-core shielded cables with drain wires to connect CL57T stepper drivers to the Mesa 7I96S Ethernet motion control card.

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
- 4 Core Shielded Cable
- Shielded Cable
- Drain Wire
---

<em>
This article describes using four-core shielded cables with drain wires to connect CL57T stepper drivers to the Mesa 7I96S Ethernet motion control card.
</em>

<h3>
🐧 <a href="https://github.com/behai-nguyen/linuxcnc" title="Index of the Complete Series" target="_blank">Index of the Complete Series</a>.
</h3>

| ![170-feature-image.png](https://behainguyen.wordpress.com/wp-content/uploads/2026/12/170-feature-image.png) |
|:--:|
| *Raspberry Pi 4B LinuxCNC: Using Four-Core Shielded Cables to Connect CL57T Drivers to the Mesa 7I96S* |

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

<a id="preface"></a>
❶ Connecting the Mesa 7I96S and closed-loop CL57T stepper drivers is described in 
detail in the article:  
<a href="https://behainguyen.wordpress.com/2025/02/16/raspberry-pi-4b-linuxcnc-wiring-the-mesa-7i96s-ethernet-motion-control-closed-loop-cl57t-stepper-driver-and-nema-23-stepper-motor/" 
title="Raspberry Pi 4B LinuxCNC: Wiring the Mesa 7I96S Ethernet Motion Control, Closed-Loop CL57T Stepper Driver, and Nema 23 Stepper Motor" 
target="_blank">Raspberry Pi 4B LinuxCNC: Wiring the Mesa 7I96S Ethernet Motion Control, Closed-Loop CL57T Stepper Driver, and Nema 23 Stepper Motor</a>.

For this stage of the build, I am using four wires for each driver. The wiring 
is illustrated below:

![clt57t-mesa-7i96s-channel-1-close-up.jpg](https://behainguyen.wordpress.com/wp-content/uploads/2025/02/clt57t-mesa-7i96s-channel-1-close-up.jpg)

This article builds on the earlier article. I am documenting this as a separate 
article because I had to do some research and seek help to ensure that the wiring 
is correct. This is the first time I have worked with shielded cable.

There are plenty of YouTube videos discussing shielded cables. I found the following 
two videos informative: 

<ul>
<li style="margin-top:10px;">
<a href="https://www.youtube.com/shorts/xV9ZoFnD6no" 
title="Drain Wire vs. Shield: Are They the Same for Earthing Termination?" 
target="_blank">Drain Wire vs. Shield: Are They the Same for Earthing Termination?</a>
</li>

<li style="margin-top:10px;">
<a href="https://www.youtube.com/watch?v=HyIg5UJHMC8" 
title="Shielding CNC Electronic Wires - How to Eliminate EMI (Interference)!" 
target="_blank">Shielding CNC Electronic Wires - How to Eliminate EMI (Interference)!</a>
</li>
</ul>

<a id="4-core-cable"></a>
❷ During my AI-assisted research into four-core shielded cables, I came across 
different types. I settled on this one:
<a href="https://www.makerstore.com.au/product/elec-cable-4s/" title="4 Core 
Shielded Cable – 14/0.20mm" target="_blank">4 Core Shielded Cable – 14/0.20mm</a>, 
since it is available locally. The cable's internal construction is illustrated below.  
The photo is taken from the vendor's website:

![makerstore-4-core.jpg](https://behainguyen.wordpress.com/wp-content/uploads/2026/11/makerstore-4-core.jpg)

The drain wire and the aluminium foil are electrically connected. 
That is, if we set  a multimetre to <code>Continuity</code>, place one probe on the 
drain wire and  the other on the aluminium foil, we should hear a continuous beep.

ChatGPT suggested that a four-core cable with two twisted pairs would potentially  
be better than this non-twisted cable. The following forum discussion 
<a href="https://en.cncarena.com/forum/thread/369718-need-some-guidance-on-which-wire-i-need-to-use/" 
title="Need some guidance on which wire I need to use" target="_blank">Need some guidance on which wire I need to use</a> 
also recommends twisted-pair cable.

<a id="impl"></a>
❸ 💡 <strong>How to Connect the Drain Wire?</strong> According to the AI-assisted 
research I have done, at the Mesa 7I96S end, the drain wire should be connected 
to the controller box's Protective Earth (PE). At the CLT57T driver end, it should 
be left unconnected and insulated. I also sought advice on the LinuxCNC forum:

<ul>
<li style="margin-top:10px;">
<a href="https://forum.linuxcnc.org/27-driver-boards/59432-how-to-wire-a-4-core-shielded-cable-drain-wire-for-clt57t-driver-to-mesa-7i96s/350994" 
title="How to wire a 4-core shielded cable drain wire for CLT57T driver to Mesa 7I96S" 
target="_blank">How to wire a 4-core shielded cable drain wire for CLT57T driver to Mesa 7I96S</a>
</li>
</ul>

The forum moderators confirmed the advice I had received from the AIs.

I arranged the four wires as follows:

<ul>
<li style="margin-top:10px;">
<span style="color:blue">Blue</span>: <code>PUL+</code>
</li>

<li style="margin-top:10px;">
<span style="color:green">Green</span>: <code>DIR+</code>
</li>

<li style="margin-top:10px;">
<span style="color:orange">Orange</span>: <code>PUL-</code>
</li>

<li style="margin-top:10px;">
<span style="color:yellow">Yellow</span>: <code>DIR-</code>
</li>
</ul>

At the Mesa 7I96S end, I am using an earth-coloured wire to extend the drain 
wire to the controller box's Protective Earth (PE) connection. The final 
arrangement is shown in the following photo:

![170-4-core-ready-made.jpg](https://behainguyen.wordpress.com/wp-content/uploads/2026/12/170-4-core-ready-made.jpg)

The four connectors on the right-hand side are for the CLT57T drivers. The three 
on the left-hand side are for the Mesa 7I96S.

<a id="impl-continuity"></a>
💡 <strong>Please note that, before applying the heat-shrink tubing, I tested the 
continuity between the ring terminal on the earth wire and the drain wire  at the 
CLT57T driver connector end, which was still exposed at the time.</strong>

✔️ Each of these cables is 50 cm (half a metre) long. According to the AI-assisted 
advice I received, this is a suitably short length for these signal cables. 
<strong>They could also be a little longer if needed.</strong> 

🙏 I tested these new shielded cables by rerunning the G-code program discussed in 
<a href="Raspberry Pi 4B LinuxCNC: Mesa 7I96S Ethernet Motion Control, Expanded to Four CL57T Drivers and Four Nema 23 Closed-Loop Stepper Motors" 
title="https://behainguyen.wordpress.com/2026/06/29/raspberry-pi-4b-linuxcnc-mesa-7i96s-ethernet-motion-control-expanded-to-four-cl57t-drivers-and-four-nema-23-closed-loop-stepper-motors/" 
target="_blank">this post</a>.

<a id="issues"></a>
❹ I made quite a few mistakes while making these four cables. 
If I were to do  it again, I think I would be able to do a much 
better job.

<ol>
<li style="margin-top:10px;">
The earth wire and the cable are secured together using a small piece of aluminium 
wire taken from a transformer. The heat-shrink tubing covers this aluminium wire. 
</li>

<li style="margin-top:10px;">
On my first attempt, I twisted the stripped earth wire and the drain wire together 
and tried to solder them, but I ended up breaking the drain wire! I stripped back a 
little more of the cable to expose enough aluminium foil, then simply wrapped the 
stripped earth wire around the foil. As mentioned earlier, I tested  the 
<a href="#impl-continuity">continuity</a> afterwards. 
</li>

<li style="margin-top:10px;">
For the remaining three cables, I simply twisted the stripped earth wire and the 
drain wire together securely and covered the connection with heat-shrink tubing. 
</li>

<li style="margin-top:10px;">
I should have exposed a little more of the insulated inner wires at the Mesa 7I96S end. 
They are too short, making it a bit cumbersome to insert them into the Mesa  7I96S 3.5 mm 
pluggable screw terminals. Let's see how it works out. If I am not  happy with the result, 
I might buy some new cable and redo all four cables. 
</li>
</ol>

<a id="concluding-remarks"></a>
❺ I don't have an oscilloscope, so I cannot measure or compare EMI levels 
before and after using shielded cables. I simply want to make this first build 
as good as I can. This is a learning process for me. If any issues arise down 
the track, I will troubleshoot them then.

Thank you for reading. I hope you find this record of my learning process 
helpful when working on your own setups. Take care and stay safe!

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