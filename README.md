# SideDot Halo

**Did the camera move, or did the fingertip tilt?** [Try the interactive reader](https://mingyuli018.github.io/sidedot-halo/) to see the difference. It opens on a synthetic example. You need no printer, camera or account.

![SideDot Halo CAD concept with four white reference dots, two rings on the moving slider and four flexible beams shown in blue.](assets/Halo-cover.png)

## Three things to try

| Select | What to watch |
| --- | --- |
| **Camera** | The whole view shifts. The four fixed dots let the reader recover the frame, so the relative travel stays near zero. |
| **Tilt**, then **Release** | The rings move together and their connecting line rotates. Watch the translation and angle change independently. |
| **Hide** | One ring disappears. The reader withholds the result instead of guessing a position. |

The demo finds the dots and rings in the image pixels. It uses a 36 × 26 mm reference rectangle and checks that the ring centres are about 17 mm apart. The midpoint gives displacement from rest. The angle of the line between the two centres gives in-plane tilt. Local photos and videos are processed in the browser tab.

![Synthetic comparison. The reader shows 0.00 mm at rest, 0.75 mm down during a tilted press and 0.03 mm after release.](assets/Halo-synthetic.png)

**These offsets are inputs to a synthetic example.** They do not establish the travel, recovery or accuracy of a printed part. Motion towards the camera can bias the estimate. There is no force measurement.

## How the fingertip would be printed

Four straight TPU beams suspend the slider in a 44 × 44 × 12 mm PETG frame. Each beam spans 9.6 mm and is 0.82 mm wide in the direction of travel. The free spans are TPU through the full height. Round ends sit inside matching pockets in the rigid parts. The CAD view colours the planned black TPU blue for visibility.

| Feed | Job |
| --- | --- |
| Black PETG | Rigid frame, slider and dark ring centres |
| Black TPU | Flexures, embedded anchors and contact pad |
| White PETG | Four reference dots and two tracking rings |
| Grey PETG | Contrasting face to help people see the moving slider |

## What I would test on a Snapmaker U1

In the offline H2D slice, three PETG colours share a nozzle and TPU has its own. Layers 57–60 require eight automatic PETG changes. The slicer estimates **1 h 35 min 40 s** and **20.58 g** for the job. No part has been printed or tested on either machine.

With a U1, I would keep one spool on each head. The printer would still switch and prime tools. I would compare time, material use, missed readings and return drift across repeated builds under the same lighting and detection settings. A simpler face without grey would test whether the extra colour earns its place. A second view would check for lifting during a press.

## Scope and background

This is an AI-assisted design and software prototype for the Snapmaker U1 Hardware Sponsorship application. Optical tracking of compliant grippers has precedents, including [the parallel-beam gripper studied by Fu and colleagues](https://www.cambridge.org/core/journals/robotica/article/variable-stiffness-robotic-gripper-based-on-parallel-beam-with-visionbased-force-sensing-for-flexible-grasping/0F00A7E41C5F3D9305D81A7AF9E70CEC). This design explores printed reference marks, captive TPU anchors and a reader that rejects incomplete views.

This repository contains the demonstration and illustrations. The mechanical design files and print project are private. No open-source licence is granted.
