# Final Project – Multilevel jewelry Holder 

## Objectives

Choose a problem that can be addressed with 3D printing/laser cutting and develop an initial design concept.

## Problem to Solve

The problem I am trying to solve with this project is that my sister needs more space to store her jewelry because she has run out of room on her current jewelry holder. Her existing holder does not provide enough storage or organization for all of her accessories. To solve this problem, I plan to design and manufacture an all-in-one jewelry holder that can store multiple types of jewelry, including earrings, bracelets, necklaces, and other small accessories. The design will focus on maximizing storage space while keeping everything organized, accessible, and easy to use. I also want the holder to be visually appealing so that it can serve as both a functional storage solution and a decorative piece for her room.

## Part 1

## Research: 

### 1.1 Spiral Design Process

The Spiral Design Process is an iterative engineering design approach that focuses on developing, testing, and improving a product through multiple design cycles. Rather than expecting the initial design to work perfectly, the process allows potential problems to be identified early and addressed through repeated evaluation and refinement.

The process consists of four main categories:

1. **Planning:** Establish the project's objectives, requirements, and design goals. Determine what needs to be accomplished during each design cycle.
2. **Risk Analysis:** Identify potential design and manufacturing problems that could affect the final product. Evaluate possible solutions before committing to a specific design.
3. **Engineering:** Develop the design through CAD modeling, material selection, prototyping, and manufacturing.
4. **Evaluation:** Test the prototype against the original requirements. Analyze the results, identify areas for improvement, and determine what changes should be made during the next design cycle.

**Application to My Project:**

I will use the Spiral Design Process to develop my jewelry holder through multiple design iterations. The initial design will focus on establishing the overall structure and determining how the different jewelry storage components will fit together.

After manufacturing the first prototype, I will evaluate potential issues such as insufficient storage space, structural weakness, and difficulty installing or removing the laser-cut jewelry bars. These findings will guide improvements to subsequent versions.

For example, if the laser-cut bars fit too loosely inside the FDM-printed frame, I can adjust the slot dimensions and manufacture another test piece before producing the entire holder. This approach will help reduce wasted materials and improve the functionality of the final design.

### 1.2 FDM Anisotropy

Fused Deposition Modeling (FDM) is an additive manufacturing process that produces parts by depositing melted thermoplastic filament in individual layers. Because the material is deposited in specific directions and bonded to previously printed layers, FDM parts do not have identical mechanical properties in every direction. This behavior is known as **anisotropy**.

FDM-printed parts are generally stronger along continuous filament paths than they are across layer boundaries. This is because the bonding between individual layers can be weaker than the filament material itself. As a result, parts may be more susceptible to separating or fracturing when loads act perpendicular to the printed layers.

**Application to My Project:**

The FDM-printed frame will support the weight of the jewelry and hold the removable laser-cut bars in position. Therefore, print orientation and layer adhesion will be important considerations when designing the frame.

For example, the slots that support the removable bars will experience forces from the weight of the jewelry and from repeatedly inserting and removing the bars. If these areas are not designed properly, the printed layers could separate over time.

Several strategies can be used to improve the strength of FDM components:

- **Print Orientation:** Position the part to minimize loads acting perpendicular to layer boundaries.
- **Infill Density:** Increase infill where additional internal support is needed.
- **Wall Thickness:** Add perimeter walls around slots and connection points to improve structural strength.
- **Material Selection:** Consider materials such as PLA for general structural and decorative components or PETG when additional toughness and flexibility are beneficial.
- **Layer Adhesion:** Use appropriate printing temperatures and settings to improve bonding between layers.

Understanding anisotropy will help me determine the best print orientation and manufacturing settings for producing a durable jewelry holder.

### 1.3 SLA Shrinkage

Stereolithography (SLA) is an additive manufacturing process that uses light to cure liquid photopolymer resin into solid layers. Although SLA printing can produce highly detailed parts with good dimensional accuracy, shrinkage can occur as the resin cures and undergoes post-processing.

Shrinkage occurs because the chemical reactions involved in converting liquid resin into a solid polymer cause the material to contract. Additional dimensional changes can occur during UV post-curing as the material continues to polymerize.

**Important Considerations:**

- Shrinkage varies depending on the resin formulation.
- Some photopolymer resins report approximately 3–10% volumetric shrinkage, although this is not a universal value.
- Post-curing can cause additional dimensional changes.
- Part geometry, orientation, and curing conditions can influence dimensional accuracy.
- Different resin formulations have different shrinkage characteristics.

It is important to distinguish between volumetric and linear shrinkage. For example, 5% volumetric shrinkage does not mean that every individual dimension will decrease by 5%.

**Strategies for Managing Shrinkage:**

1. Select a resin with suitable dimensional stability.
2. Follow the manufacturer's recommended washing and curing procedures.
3. Measure parts after post-processing rather than relying entirely on their original CAD dimensions.
4. Manufacture test pieces to determine the actual dimensional changes.
5. Apply dimensional compensation when consistent shrinkage has been measured.

**Application to My Project:**

My primary design will use FDM printing for the main structure and laser cutting for the removable jewelry bars. However, understanding SLA shrinkage is important when comparing different manufacturing processes and considering alternative ways to manufacture components.

If SLA printing were used for any components requiring precise connections, shrinkage could affect the dimensions of slots and mating surfaces. This could cause parts to become too tight or too loose during assembly.

For this reason, any SLA components would need to be measured after washing and curing to ensure that the final dimensions meet the design requirements.

### 1.4 Laser Cutting Kerf

Kerf is the amount of material removed by a laser during the cutting process. Although the laser follows a specific path defined by the CAD drawing, it removes a small amount of material around that path. This causes the final dimensions of the cut component to differ slightly from the original design.

Typical laser kerf widths can range from approximately 0.1–0.3 mm, depending on the material, thickness, laser focus, and machine settings.

Kerf affects different features in different ways:

- **Outside Dimensions:** Material is removed from the edges, making the finished part slightly smaller.
- **Internal Cutouts:** Material is removed from the inside edges, making holes and slots slightly larger.
- **Tabs and Slots:** Components designed with identical CAD dimensions may not fit together as intended.

**Methods for Compensating for Kerf:**

1. **Kerf Measurement:** Cut a test pattern using the intended material and laser settings. Measure the resulting dimensions to determine the actual kerf.
2. **Offset Compensation:** Adjust the CAD drawing or laser software to account for the material removed during cutting.
3. **Test Fits:** Manufacture small test pieces with different slot widths to determine the dimensions that produce the desired fit.
4. **Tolerance Adjustments:** Include additional clearance when designing components that need to slide together or be repeatedly removed.

**Application to My Project:**

Kerf compensation will be especially important because I plan to use laser-cut bars that slide into openings in the FDM-printed frame. These bars will contain small holes for holding earrings, making dimensional accuracy important for both storage and assembly.

The connection between the laser-cut bars and the printed frame will require particular attention. If the slots are too large, the bars may move around or fall out. If the slots are too small, the bars may not fit into the frame.

To address this, I plan to manufacture a small test piece containing several different slot widths. I can then compare the fits and determine the appropriate clearance before manufacturing the final jewelry bars.

### 1.5 Research Conclusion

The research identifies several manufacturing considerations that will influence the design and development of my jewelry holder.

| Research Topic | Design Consideration |
|---|---|
| Spiral Design Process | Develop, test, evaluate, and improve the design through multiple iterations. |
| FDM Anisotropy | Select an appropriate print orientation and strengthen areas that experience repeated loading. |
| SLA Shrinkage | Account for possible dimensional changes when designing components that require precise fits. |
| Laser Cutting Kerf | Measure kerf and adjust slot dimensions to achieve a reliable sliding fit. |

The most important manufacturing consideration for my project will be ensuring that the FDM-printed frame and laser-cut bars fit together correctly. Since these components will be manufactured using two different processes, their original CAD dimensions may not produce the intended fit.

I will need to manufacture test pieces, measure the results, and adjust the design accordingly. Applying these research findings throughout the design process will help reduce manufacturing errors, minimize wasted materials, and improve the functionality of the final jewelry holder.

## 2. Problem Definition

I identified three everyday problems that could be addressed through product design and manufacturing.

### 2.1 Limited Jewelry Storage
My sister has run out of room on her current jewelry holder. She needs additional space to organize earrings, bracelets, necklaces, and other accessories.

### 2.2 Disorganized Desk Storage
Small items such as pens, tools, and USB drives can clutter a workspace when they do not have designated storage locations. A compact desk organizer could help keep these items organized.

### 2.3 Limited Accessory Storage
Smaller personal accessories, such as watches, hair clips, and rings, can easily become disorganized or misplaced. A dedicated storage solution could make these items easier to organize and access.

## 3. Problem Selection

### Selected Problem: Limited Jewelry Storage

I selected the jewelry storage problem because my sister needs a larger and more organized way to store her accessories. I want to create an all-in-one holder that accommodates earrings, bracelets, necklaces, and smaller items.

I plan to use FDM printing for the main structure and laser cutting for removable jewelry bars. This combination will allow me to create a functional design while exploring how different manufacturing processes can work together.

## 4. Concept Development

### Initial Design

My concept is a vertically oriented jewelry holder with multiple storage sections. The main structure will be FDM printed, while laser-cut bars will slide into openings in the frame to hold earrings.

Additional sections will provide storage for bracelets, necklaces, and smaller accessories.

Here were some pictures of my example images that I baised my design after:

<img width="1180" height="1572" alt="C673F42D-B97D-4A9C-8979-829D7ECF05A7" src="https://github.com/user-attachments/assets/cb2c4018-dd3d-4ebb-8867-f3e9f4ee87fd" />

<img width="603" height="1311" alt="Screenshot 2026-11-15 at 9 43 45 PM" src="https://github.com/user-attachments/assets/c68016c0-7fb9-4a09-8e62-9eb7fccd4b2d" />

<img width="2024" height="3032" alt="IMG_2006" src="https://github.com/user-attachments/assets/70a057fa-f995-456d-a42b-b23f92592835" />

My idea is to combine the staircase like design of the first image with the top bars for bracelets and necklaces from the 2nd and third images. The idea is to combine two great ideas into one. 

### CAD Development

I will develop the design in CAD and make adjustments based on peer feedback and manufacturing limitations. Important considerations include structural strength, print orientation, material thickness, and clearances between the printed frame and laser-cut bars.

Rough CAD design: 

<img width="922" height="796" alt="image" src="https://github.com/user-attachments/assets/64326dfb-70fb-4f68-a581-6e33149b4060" />

## 5. Testing Critical Features

The main feature I need to test is the connection between the FDM-printed base and laser-cut bars.

I plan to manufacture the base first and measure its actual openings using calipers. I will then use those measurements to design the laser-cut bars, accounting for material thickness and laser kerf.

After cutting the bars, I will test their fit to ensure they slide into the base without excessive force while remaining secure enough to support jewelry. If necessary, I will adjust the dimensions before manufacturing the final components.

## 6. Video Presentation
<video controls width="320" src="https://github.com/user-attachments/assets/046c3d3e-090f-4d60-8dd3-3d0c0af2cda9"></video>

## Part 2

Feedback worksheet: 
<img width="4284" height="5712" alt="IMG_2088" src="https://github.com/user-attachments/assets/bf34b90e-57cd-4972-9778-83d7f424f17c" />

<img width="3024" height="4032" alt="IMG_2089" src="https://github.com/user-attachments/assets/819ede29-b271-4a26-a006-ff27d919090b" />

<img width="3024" height="4032" alt="IMG_2086" src="https://github.com/user-attachments/assets/da95b19c-38a2-4406-9799-f64da92903da" />

<img width="3024" height="4032" alt="IMG_2087" src="https://github.com/user-attachments/assets/f61b3a79-e3ca-4372-a09d-6444355d9cdf" />

## Design Improvements Based on Peer Feedback:

I used the feedback from my peers to make two improvements to my design. First, I reduced the diameter of the holes to improve the fit of the jewelry components. Second, I moved the necklace and bracelet holders from the sides to the back of the structure. This change makes the part easier to orient and manufacture using the FDM 3D printer while maintaining the functionality of the holders. I also made a small holder for the small card that I printed my sisters innitals on it for some estetic changes:

## Parametrically designed/ Relation:

<img width="1354" height="1464" alt="image" src="https://github.com/user-attachments/assets/bec65960-2048-449c-a73e-9422d28c6679" />

## Slides for precentation link:

https://docs.google.com/presentation/d/1LATkkcpoEs_-S6OwmjUwUL5k_IfIuV-pmoLl_uVOpyY/edit?usp=sharing

## CAD process and Final CAD:

First I made the base that the part is gonna stand on:

<img width="690" height="790" alt="image" src="https://github.com/user-attachments/assets/8615d791-4721-45f1-aa37-53669d5efb2f" />

Then Extruded it just a bit:

<img width="482" height="654" alt="image" src="https://github.com/user-attachments/assets/4d49644b-b387-4e68-854e-f762015ab739" />

I noticed I didnt need the entire base so I cut a section out so that you can store things underneath it:

<img width="578" height="704" alt="image" src="https://github.com/user-attachments/assets/6f6b4d58-a9c6-46ee-b1ce-9341c9b93aea" />

<img width="484" height="662" alt="image" src="https://github.com/user-attachments/assets/0c605692-947e-4058-b368-4b99aad35369" />

Made the holder for the innital card:

<img width="752" height="498" alt="image" src="https://github.com/user-attachments/assets/07f757ac-44bf-4016-9393-59abc106e42b" />

Then added rounds so that the edges were not sharp:

<img width="760" height="502" alt="Screenshot 2026-11-26 201141" src="https://github.com/user-attachments/assets/28bff7c7-fc92-4dc7-a751-f1a7234b66ef" />

<img width="778" height="572" alt="Screenshot 2026-11-26 201123" src="https://github.com/user-attachments/assets/e882b483-e3a0-4529-9f57-27b461334c59" />

Made all sketches for the beams of the earring holders: 

<img width="1152" height="774" alt="Screenshot 2026-11-26 201323" src="https://github.com/user-attachments/assets/282ceaa7-3361-423a-9136-3ddce6943314" />

<img width="1114" height="742" alt="Screenshot 2026-11-26 201310" src="https://github.com/user-attachments/assets/9a4a0e73-6ad7-4fa7-bb62-df8704acd816" />

<img width="868" height="552" alt="Screenshot 2026-11-26 201241" src="https://github.com/user-attachments/assets/50033a45-79be-4433-8bfc-f7b66889cb3d" />

Then extruded the beams and added the lips:

<img width="1066" height="702" alt="Screenshot 2026-11-26 201625" src="https://github.com/user-attachments/assets/2d4c2d80-c346-414d-af8d-e1a80f3d3263" />

<img width="1178" height="714" alt="Screenshot 2026-11-26 201607" src="https://github.com/user-attachments/assets/5305af33-2506-4a7d-8156-85810c80f676" />

<img width="1064" height="732" alt="Screenshot 2026-11-26 201549" src="https://github.com/user-attachments/assets/07bb4779-4290-4848-a063-22de040070a9" />

<img width="1304" height="882" alt="Screenshot 2026-11-26 201529" src="https://github.com/user-attachments/assets/5f6b6b4c-ebda-40f5-8925-34c06af7b1bc" />

<img width="1122" height="780" alt="Screenshot 2026-11-26 201502" src="https://github.com/user-attachments/assets/c0d4e8e4-8805-421e-97b2-2966ce2aa6b1" />

<img width="1292" height="788" alt="Screenshot 2026-11-26 201426" src="https://github.com/user-attachments/assets/50cc487c-2cf4-4064-b975-fac896f1d472" />

Added some supports:

<img width="1022" height="400" alt="image" src="https://github.com/user-attachments/assets/a90b8a5d-baf8-4867-abeb-896d2903d102" />

Added the back beams for necklaces and bracelets:
<img width="894" height="310" alt="Screenshot 2026-11-26 201828" src="https://github.com/user-attachments/assets/9d1c07e5-594b-4cd9-bd39-410feccff192" />

<img width="1018" height="434" alt="Screenshot 2026-11-26 201839" src="https://github.com/user-attachments/assets/e35b9b8e-fb30-4eed-b117-4129e4ee4ae5" />

<img width="1008" height="346" alt="Screenshot 2026-11-26 201848" src="https://github.com/user-attachments/assets/f93df329-4394-4764-a065-796e566c7c02" />

<img width="1142" height="226" alt="Screenshot 2026-11-26 201857" src="https://github.com/user-attachments/assets/7f9cfe62-63b8-4296-bb47-e163d24bd81c" />

Rounded the rest of the part so the sharp edges were cleaned up as much as I could: 

<img width="640" height="440" alt="Screenshot 2026-11-26 202135" src="https://github.com/user-attachments/assets/f4bd71d1-ed5c-402b-b7ff-d9c25af901c9" />

<img width="582" height="558" alt="Screenshot 2026-11-26 202125" src="https://github.com/user-attachments/assets/6cfb1b50-0b58-4b14-bf5d-f1fab50d9c0c" />

<img width="628" height="420" alt="Screenshot 2026-11-26 202113" src="https://github.com/user-attachments/assets/b6178091-a59c-41c5-b0a7-b3d9cb6d2e9f" />

<img width="740" height="258" alt="Screenshot 2026-11-26 202102" src="https://github.com/user-attachments/assets/bab31bd3-49be-43bf-a7be-6996e21019a5" />

Final Part: 

<img width="1440" height="958" alt="image" src="https://github.com/user-attachments/assets/c43025a6-4387-4d91-89ec-434bc74f4557" />

<img width="4284" height="5712" alt="IMG_2080 (1)" src="https://github.com/user-attachments/assets/bb72bd42-db8c-477d-8aeb-f20f65f17dca" />

<img width="4284" height="5712" alt="IMG_2081 (1)" src="https://github.com/user-attachments/assets/0a46a7bb-e3d2-4618-a89d-cf1e960e1eac" />

Video:


<video controls width="320" src="https://github.com/user-attachments/assets/e6aa97e6-4f26-4598-8d52-352f180a6707"></video>



