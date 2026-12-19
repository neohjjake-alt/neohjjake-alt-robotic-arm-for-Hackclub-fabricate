---
title: "Dummy robot arm"
github: "https://github.com/neohjjake-alt/neohjjake-alt-robotic-arm-for-Hackclub-fabricate"
description: "A 6 axis robot arm driven by a diy cycloidal or planetary drives.  A controller made from  2 mcu (arduino nano and an esp32 super c3). I plan to use topology optimization to reduce unnecessary weight while maintaining structural strength, potentially increasing payload capacity. Might add on a camera that can be connected to a thrifted linux host.\nI  aim to build a low-cost robotic arm using salvaged electronics, 3D-printed mechanisms, and custom control hardware (pref board style).\n\nDownloaded my images so time does not correlate with the time spent and the timestamp of the images"
created_at: "2026-12-15"
total_time: "12h 36m"
---

# December 15, 2026: Initial robotic arm and controller design.
<!-- fabricate:entry 6459 -->

While trying to brainstorm a compact 6 axis stepper motor shield for an esp32 super mini c3. Brainstorming with ai... I presented 2 sizes it and we concluded that the larger design was necessary for the added arduino nano which was used as an extension of gpio pins due to the restricted gpio pin count on the esp32. The esp32 communicates with the arduino nano via I2C.
Due to my budget principle. I always aim for a low cost project by salvaging parts from second hand sources or from scrap. 
Ive came to a final design concept after testing out many layouts which is in progress of soldering.
there are more plans but im focusing in the main hardware.

Currently Ive soldered on the 6 motor driver female headers with their respective 50v 100uf caps to filter. barrel jack input with a power indicator led. Ive also soldered the 6 step pins to the esp32.
With estimate, I think up to this point-took a total of 3 hours although some of it was looking for smd components.

![](https://fabricate.hackclub-assets.com/68882af7f8d869ce9f02fa4975d7b14d0732c45b86ab355b5cb8bbc492393dc8/image-webp/image%20%282%29.png)
![](https://fabricate.hackclub-assets.com/1d16abb7efdec54c651c0df1f9e3b106dd498e667ad82462cc9fd0e53b79b3fb/image-webp/Image%20Dec%2015%2C%202026.png)
![](https://fabricate.hackclub-assets.com/8319c45877febbd106077aa364e95f0af3a0b76de9cb379121349fe425c58f39/image-webp/Dec%2015%2C%202026%2C%2007_52_04%20PM.png)
![](https://fabricate.hackclub-assets.com/d9f40ba6dee61248ea6ccde176844c2b8caba87823a67aa1101d22395fdfb507/image-webp/Dec%2015%2C%202026%2C%2007_51_40%20PM.png)
![](https://fabricate.hackclub-assets.com/688f56e40a1908b051a34cbc4e6b7e145b90412db37c40950643280e610e309b/image-webp/Dec%2015%2C%202026%2C%2007_51_30%20PM.png)
![](https://fabricate.hackclub-assets.com/5818c30c3a678da94e5c717894eac28455d3c274c45e55fe491918499a6b5067/image-jpeg/1000008970.jpg)
![](https://fabricate.hackclub-assets.com/d3f5050b49288c8b289e9067441a519f3d6041d540cc94fb6aee58fadca365a5/image-jpeg/1000008968.jpg)
![](https://fabricate.hackclub-assets.com/01db94a8ca1524de7f8e65dbb1c0fb76dc561405422a8257f68f6299c09c33ac/image-jpeg/1000008975.jpg)
![](https://fabricate.hackclub-assets.com/17ab96390c0549443482df8b71d4e99d6dde362716342fc304b4793a75586550/image-jpeg/1000008967.jpg)

**Total time spent: 3h**

# December 15, 2026 (entry 2): Quickly soldered on voltage dividers for the nano pins
<!-- fabricate:entry 6470 -->

I had to add voltage dividers for each pin of the nano since the esp32 runs in 3v3. I dont want to fry the esp32 and the tmc2209(not on hand right now). These pins are meant to connect to the dir pins of each driver.
I used 3.3k and 2.2k voltage dividers to turn 5v to 3v a (safe range)
I considered having a single common gnd with just one resistor but it electrically couples the dir soI had to rethink and verify before soldering. Ai helped me correct this false logic. 
I considered salvaging smd resistors to preserve space but i could not find all that i need so I just resorted to soldering through hole resistors below the nano since not much will go under the nano.

![](https://fabricate.hackclub-assets.com/81b01409186de489f1c00085f0d2d2da9b43f86b8a37e2b35cd9990e0ff4cb8d/image-jpeg/1000008985.jpg)
![](https://fabricate.hackclub-assets.com/e5e5ffa28a8c2c87afecfc393d9bf2f69353e46cdc3cf133248ac85c8cb6ffff/image-jpeg/1000008989.jpg)
![](https://fabricate.hackclub-assets.com/58be6d6d064214019b4872ab724020c378166ded2448979dcd1d31f38b332a77/image-jpeg/1000008988.jpg)
![](https://fabricate.hackclub-assets.com/b3be7695f00f97fd2172a01aa1d7dc8b20928c62a73d6b2772048d8f5db884f8/image-jpeg/1000008984.jpg)

**Total time spent: 36m**

# December 16, 2026: started to model my cyclodial gearbox (16:1)
<!-- fabricate:entry 6649 -->

Before modeling, i had to gather spare parts from my salvage pile. ive salvaged a total of 600mm+ long 6mm diameter steel cylinders scrapped from inkjet printers. I also had to look for bearings that i have on hand. im planning to use 2, 608 bearings for the eccentric part of the gearbox.
I had to brainstorm with ai since i had no idea how a cyclodial gearbox actually works, i just knew how it moved.
To keep costs low, i chose to use 24mm ling pins to save steel and also make it lighter and compact
here is the dimensions i plan to use: 

>Reduction ratio-16:1
>Housing inner diameter-64 mm
>Housing outer diameter-66.5 mm
>Outer wall thickness-1.25 mm
>Stationary pin count-17
>Stationary pin diameter-6 mm
>Stationary pin length-24 mm
>Pin pitch circle diameter-52 mm
>Gap between pins-3.555 mm
>Motor boss opening-22.5 mm
>Internal housing height-17 mm
>Cycloidal disk count-2
>Cycloidal disk thickness-7 mm
>Lobes per disk-16
>Eccentricity-0.5 mm
>Eccentric bearing dimensions-8 × 22 × 7 mm
>Motor shaft diameter-5 mm
>Planned output shaft diameter-8 mm

![](https://fabricate.hackclub-assets.com/1175fd970aedd3b471f9d4a2ea4014d25354df302ac2022bfb7d7cefe7e88a17/image-png/Screenshot%202026-12-16%20234935.png)
![](https://fabricate.hackclub-assets.com/a951068d592a827b997fdc699d99b330bf3c63b9a7ea21a17c09b6254c9961dc/image-png/Screenshot%202026-12-16%20233706.png)
![](https://fabricate.hackclub-assets.com/9a0910c70c3030b52c1fd7fe7d0f2f45965ebecd1409ddc05fc2833be8548d2f/image-png/Screenshot%202026-12-16%20233227.png)
![](https://fabricate.hackclub-assets.com/787237ffeae589b4e412caec61972e1a424509f4d96557bc9d67873c4cd5c888/image-png/Screenshot%202026-12-16%20233218.png)
![](https://fabricate.hackclub-assets.com/07452a54606b0d8da7193c9008246e903fc659a1508bc7f9bb30e082543f4bed/image-png/Screenshot%202026-12-16%20230417.png)
![](https://fabricate.hackclub-assets.com/62fd1d57aec632d28a414611d7e5a8a6d26ef38631e7d423aa9f1822027d14b5/image-png/Screenshot%202026-12-16%20225801.png)
![](https://fabricate.hackclub-assets.com/a36f31eb9c8659579ea30eb6649e1b58c34d2b1d659078b484942ff31cc11e6e/image-png/Screenshot%202026-12-16%20225320.png)

**Total time spent: 2h**

# December 17, 2026: added the 2 cyclodial disks,camshaft and mounting rods
<!-- fabricate:entry 6730 -->

generated and calculated the disk's shape.
I learnt that there are different types. one where the succeeding disks arent connected to the camshaft which was my intial plan but it made the ratio go from 16:1 to 256:1 which is very slow.
So I chose the one where it drives both disks.
many problems came about when trying to model this:
i did not know i had to rotate 180 for the next disk with the camshaft so it stayed at the center creating misaligned output pin holes then rotated the cycloidal shape by 11.25 degrees excluding the output pin holes.
same with the output disk. i based it on the origin of the top plane but that origin was for the center of the first cyclodial disk. So again, i had to move it into where the camshaft's center is.
i encountered a final problem.
How could I move the output disk without making it float freely and also rub on the walls. 
I thought of adding mini bearings to the walls, but it interfered with the stationary pins.
then i moved the bearing into the output disk itself!
Speaking of the output disk, the diameter is 40mm. Now the program that helped me created hard limits on my dimensions, so i had to edit it in onshape.
Im using 3,8mm diameter rods that stick out of the output disk as a mounting guide.

![](https://fabricate.hackclub-assets.com/cca9a059cf9d84991e5a458fe256e8bd9651ca72f15ad7d3ccba5a03b8e8458b/image-png/Screenshot%202026-12-17%20214750.png)
![](https://fabricate.hackclub-assets.com/075006746151c1147c9bdc574463575d47922b14cf0bcfe576ce26b8a0ef792e/image-png/Screenshot%202026-12-17%20214557.png)
![](https://fabricate.hackclub-assets.com/b5b08d99eda93d4ea961a3496789fc5d11908f2d143d8c43e8a3722bcb21bba6/image-png/Screenshot%202026-12-17%20214446.png)
![](https://fabricate.hackclub-assets.com/cfacae6e743ea4a3b0ef130372d92d6c281426fde1638ed110bc7fa8eeea2102/image-png/Screenshot%202026-12-17%20213644.png)
![](https://fabricate.hackclub-assets.com/fa16186f12a147d086635ee5fa564e88ffc69269f5878849ed94ce61b678cb91/image-png/Screenshot%202026-12-17%20213308.png)
![](https://fabricate.hackclub-assets.com/dff6e32ef8974016bdd6c5157b34bc84aa059b6f56cfe6a681679de9c3591607/image-png/Screenshot%202026-12-17%20213132.png)
![](https://fabricate.hackclub-assets.com/24dcfc554e806c5084fbd98bcc289703f8e7cdd8d0417460dda620b23dedb3be/image-png/Screenshot%202026-12-17%20210536.png)
![](https://fabricate.hackclub-assets.com/d4b8a361c09994d1e468a15abac7fe22897b65c18c053aba73a6c2ae462c4012/image-png/Screenshot%202026-12-17%20205135.png)
![](https://fabricate.hackclub-assets.com/ca171d6d1673f534b333207b62c5400f42efbad0e3517e4d491922dfdec3c11d/image-png/Screenshot%202026-12-17%20205025.png)
![](https://fabricate.hackclub-assets.com/934cb65eb75e2eab1522453481e7129e86ff4b7435a6d962b3d834a4bffded96/image-png/Screenshot%202026-12-17%20204851.png)
![](https://fabricate.hackclub-assets.com/1ab8f17de6b0d7b28a51ac881f719247508d16a00d160cc5565740a734a2752e/image-png/Screenshot%202026-12-17%20203554.png)
![](https://fabricate.hackclub-assets.com/ddd27c9ba34a7ad49f66cf0711320c624072f56bc94445d122d432084d6ee7fc/image-png/Screenshot%202026-12-17%20203518.png)
![](https://fabricate.hackclub-assets.com/548add33a8067ac992041eed62c4c5eb40d7f5b1c9839749c4774b1df9617424/image-png/Screenshot%202026-12-17%20203156.png)
![](https://fabricate.hackclub-assets.com/463c2df883f106cf3f414e6b18432054ac9a6bc41f8c9b18b4755830f0a4d29f/image-png/Screenshot%202026-12-17%20201529.png)
![](https://fabricate.hackclub-assets.com/7f24483c21bc6ce214da039259795621a6a7ccf2bb48eef838fa0ea754859907/image-png/Screenshot%202026-12-17%20201251.png)
![](https://fabricate.hackclub-assets.com/96473eec25a546cefb0084a434887f92d46fe1ce464732e87208b8e5aaf83d1c/image-png/Screenshot%202026-12-17%20200545.png)
![](https://fabricate.hackclub-assets.com/67d6caad987fa77d750665240595a70e30827e1fd5369b9df5bfb9cf72b45c32/image-png/Screenshot%202026-12-17%20200006.png)
![](https://fabricate.hackclub-assets.com/07160f1c7d6f74a810480cb70ea6531c6442caa6c4876cfa30a4838ce4dcece4/image-png/Screenshot%202026-12-17%20195051.png)
![](https://fabricate.hackclub-assets.com/2d3b1d4a24d30c915cd2e0f348b94f3cc138bcf6ee9a4422877659261fa59f15/image-png/Screenshot%202026-12-17%20192833.png)
![](https://fabricate.hackclub-assets.com/33e5f6fb820255ea3609a82fecd9d634ac646e1808cc7c0d96306363f51822d0/image-png/Screenshot%202026-12-17%20183400.png)

**Total time spent: 4h**

# December 19, 2026: creating the elbow arm. and exploring topology optimization.
<!-- fabricate:entry 6932 -->

Using implicit's program (https://implicit.build/app) I found out that there are more ways to optimize a model! I could optimize the lattice of a 3d print. Knowing my mix up, i switched to topology optimization. An this is where i struggled with settings. I was expecting an organic framework with most material that dont experience the stress of the load gone.
All i needed to optimize properly is to actually calulate the newtons of load on each load. (30 om the x axis and -30 on the y axis) I had to make 2 cases to account for both mounting areas which left me a proper simulation since i first simulated the load on surfaces where the mounting is at. but i just needed to make 2 cases where i had to have one side as supports and the next as the load area. and vise versa.
All i needed was to explore and actually read the labels of the settings. so most of it was just learning.
>>>>Results
>Final arm weight=77.5 g
>Material reduction=71%
>Retained stiffness=67%
>Simulated safety factor=14.22
>Minimum thickness=4mm
>Load cases=2
>Applied force magnitude=42.4N

![](https://fabricate.hackclub-assets.com/6f6fb8f2378bf07769f0f323845dc57530c5202b4998eae5aca48bd70602b596/image-png/Screenshot%202026-12-19%20090117.png)
![](https://fabricate.hackclub-assets.com/23a352a5e135f77bf9ae4860c97e1ef859361782510fa7f056a3b117831ff78f/image-png/Screenshot%202026-12-19%20083144.png)
![](https://fabricate.hackclub-assets.com/cb3847469e80ebb5124df5e8db175da27c4afbfd44b61e323681b6416c6f7513/image-png/Screenshot%202026-12-19%20082621.png)
![](https://fabricate.hackclub-assets.com/bfae53760b664de94a5e8cda14a73d19614e5c2ce24d7ce5b16a7200b184f62a/image-png/Screenshot%202026-12-19%20081637.png)
![](https://fabricate.hackclub-assets.com/d32600835c57ec650385968dcd78303f68c16e6f407995f1acab266b7ace7b13/image-png/Screenshot%202026-12-19%20081128.png)
![](https://fabricate.hackclub-assets.com/1f4671fee1819450b23f669930b37aa067531caa09d728bcb2bcb1512f50fd38/image-png/Screenshot%202026-12-19%20080952.png)
![](https://fabricate.hackclub-assets.com/533e442ccc30d69d0ca0b1e9569fc438b68a20c402874ed49eecce0434a0d477/image-png/Screenshot%202026-12-19%20080320.png)
![](https://fabricate.hackclub-assets.com/ace367afd916338aee364d2d81f2b7d8ab7036904b16b574a952486da1cfa1c6/image-png/Screenshot%202026-12-19%20074747.png)
![](https://fabricate.hackclub-assets.com/7fedc43e29844c9c28956619a6591ea00d3f43a89a284eb4a89d1a5add0eedda/image-png/Screenshot%202026-12-19%20073420.png)
![](https://fabricate.hackclub-assets.com/7b662e2c9d044734f01651d99e7488bb5a147d29a35e06ae1da3c1399188e81a/image-png/Screenshot%202026-12-19%20073405.png)
![](https://fabricate.hackclub-assets.com/d754ab82140cd4e24bb05994ab060313fde1446aae1af926f02d1cb972e7ebb1/image-png/Screenshot%202026-12-18%20234813.png)
![](https://fabricate.hackclub-assets.com/db3cc4cdc923d5e26dbd669913a185389c247f17abcda4977b7a14f956554c02/image-png/Screenshot%202026-12-18%20233227.png)
![](https://fabricate.hackclub-assets.com/c073e217721ab9c04a633d89a6829fb2f6455784dfe8b22406fe11509f630e66/image-png/Screenshot%202026-12-19%20091637.png)

**Total time spent: 3h**
