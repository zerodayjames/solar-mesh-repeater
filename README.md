# Solar Mesh Repeater

![Sci-fi jungle mesh network artwork from the project workbench](images/workbench-banner.png)

*Assembly photographs throughout the guide show the actual build. Click any process photo for a full-size view.*

A photographic build guide by zerodayjames.

[![Earlier solar repeater build showing the solar panel, enclosure, antenna and mounting hardware together](images/earlier-complete-solar-build.jpg)](images/earlier-complete-solar-build.jpg)

*An earlier build showing the complete solar-panel, enclosure, antenna and mounting arrangement. Component details differ from the build documented below.*

> [!CAUTION]
> **STOP — CONNECT BOTH ANTENNAS BEFORE EVER CONNECTING POWER.**
>
> Attach the correct LoRa antenna and the BLE antenna before plugging in the battery pack or a live USB-C cable, including during bench testing and firmware installation. Transmitting without a suitable antenna load can damage the RF output stage. Disconnect power before changing antenna connections.

This build combines a RAKwireless WisBlock booster kit, solar panel, protected parallel battery holder, and printed mounts in a compact outdoor enclosure. Use the layout as inspiration and adapt it to your mounting surface and service-access needs.

**Suitable as a build approach for both 1 W and non-1 W WisBlock variations.** The enclosure, solar-panel bracket, protected battery pack and layout techniques can be adapted to standard-power WisBlock nodes as well. The photographs document the 1 W version. Check your actual base-board mounting pattern, connectors, power requirements and clearances, and select firmware for your exact hardware. The supplied STL is for the base-board pattern documented below; it is not a universal mount for every WisBlock base-board revision.

**Firmware-versatile by design.** This enclosure, solar-power and mounting approach can be used with MeshCore, Meshtastic, Reticulum-compatible radio setups, or other LoRa protocols with firmware support for the selected RAK WisBlock hardware. Choose firmware that explicitly supports your exact core, radio module and any booster—not just the WisBlock family name. Firmware determines the device’s role and network compatibility; sharing LoRa hardware does not make different protocols interoperable.

The photographed build was commissioned with MeshCore. [Meshtastic documents support for the WisMesh 1 W kit](https://meshtastic.org/docs/hardware/devices/rak-wireless/wismesh/1w-booster/). For Reticulum, [RNode community firmware documents RAK4631 support](https://github.com/Reticulum-Community/RNode_Firmware_CE/blob/master/Documentation/BUILDING.md); that does not establish support for this RAK3401/RAK13302 stack. An RNode radio interface also needs a host running Reticulum for network operation, which changes the power and enclosure requirements.

The 1 W description identifies the photographed hardware class, not a measured transmit-power result. This guide does not distribute firmware or deployment settings.

## Before you build: skills and tools

Basic soldering, polarity checks, drilling, and dry-fitting are required. Have a temperature-controlled soldering iron, solder, flux, wire strippers, small wires, heat-shrink tubing, heat gun, multimeter, drill/step bit, calipers, screwdrivers, snips, small pliers, and eye protection available. A soldering station or helping hands makes wiring easier.

The printed parts in this build used black ASA and a Bambu Lab H2S with a 0.4 mm nozzle. Use an appropriate enclosed printing setup and ventilation for ASA. Review the model and slice before printing; a printer-specific sliced file is not a universal print file.

**Connect the correct LoRa and BLE antennas before connecting the battery or powered USB.** Check the supplied antenna's label: “BLE Antenna” belongs on the BLE connection. Do not transmit into an unterminated LoRa output.

Work on the holder with cells removed and all power disconnected. Source reliable, matched, healthy cells separately. This guide covers building the holder and connecting its protection board; it does not cover salvaging cells from tool batteries.

## Bill of materials: one repeater

| Component | As built | Quantity |
|---|---|---:|
| WisMesh booster starter kit | RAK10724 battery-powered version: RAK19007 base, RAK3401 core, RAK13302 booster | 1 kit |
| LoRa antenna | ALFA AOA-915-5ACM | 1 |
| BLE antenna | Supplied with kit | 1 |
| Antenna pigtail | Superbat 6-inch RG178, U.FL/IPEX to N-female four-hole flange | 1 |
| Enclosure | AIRTAK hinged clear-cover box, 200 × 100 × 70 mm (7.9 × 3.9 × 2.8 in) | 1 |
| Solar panel | Soshine 5 V / 6 W | 1 |
| Cell holder | Dual 18650 holder modified for parallel connection | 1 |
| Cells | Compatible matched rechargeable 18650 cells | 2 |
| Protection module | Voltaic Enclosures v2.0C PCM with cables | 1 |
| Wiring | Battery jumper, solar connector pigtail, insulation and strain relief | As needed |
| Vent | Amphenol LTW VENT-PS1NBK-N8001 | 1 |
| Printed parts | Soshine bracket set and custom RAK base-board mount | 1 set each |
| Internal attachment board | Removable plastic mesh panel included with the AIRTAK enclosure | 1 included; no separate purchase |
| Sealing supplies | Black 3M 5200 adhesive/sealant, rubber splicing tape, quality electrical tape; see [sealant timing](#sealant-timing-and-positioning) | As needed |
| External mount | Square U-bolts and mounting bracket in this build | Suit installation |

The enclosure is sold as IP67; drilling and modifying it does not give the finished assembly a verified IP rating.

### Fasteners used

| Joint | Hardware used | Notes |
|---|---|---|
| RAK base to printed posts | M2 × 6 mm hex-socket screws | Three installed; fourth head interfered with booster |
| Battery holder to mesh | M2 × 8 mm screws, washers and nuts | Check rear clearance |
| Printed RAK mount to mesh | M2 × 10 mm screws, washers and nuts | Check rear clearance |
| Solar bracket pivots | Two 1/4-20 × 2 in bolts | Washers and nuts as required |
| Solar panel to bracket | Four 1/4-20 × 1 in bolts | Washers and nuts as required |
| Antenna flange | Fit to actual flange and enclosure wall | Confirm head clearance before sealing |

The builder used an existing Sutemribor M2/M3/M4 stainless assortment. Do not assume a kit's contents or a fastener length will fit every revision.

## How power flows

```mermaid
flowchart TD
  S[Soshine solar panel] --> J[Solar connector pigtail]
  J --> R[RAK base SOLAR input and onboard charger]
  H[Two-cell parallel holder] <--> B[PCM battery-side terminals]
  B <--> P[PCM protected power-side terminals]
  P <--> I[RAK base BATTERY input]
  R <--> I
```

The PCM protects the battery circuit; it is not the solar charger. Follow the exact board's documentation and terminal markings. Verify connector polarity with a meter before mating connectors—matching plugs or wire colors alone are not proof of correct polarity.

The RAK3401 core uses a Nordic nRF52840 processor, not an ESP32. See the [RAK3401 documentation](https://docs.rakwireless.com/product-categories/wisblock/rak3401/overview/) and the [starter-kit product page](https://store.rakwireless.com/products/meshtastic-1w-lora-booster-kit-rak3401?variant=46639158689990) for the actual module combination.

## 1. Print and dry-fit

### Sealant timing and positioning

**Plan the solar-panel mount seal and antenna-flange seal together.** The builder allowed up to 72 hours for drying/setting and found the applied sealant extremely runny. Doing both in the same session can reduce separate waiting periods, but makes positioning and controlling runoff more difficult. Support the assembly so both fresh beads remain stable; if that is impractical, seal one area at a time. Keep runoff away from connectors and the vent.

**72 hours is a build-planning allowance, not a guaranteed full cure.** For standard black 3M 5200 (05205), [3M's marine catalog](https://multimedia.3m.com/mws/media/2604260O/total-solutions-for-marine-repairs.pdf) lists 24–48 hours to become tack-free and 5–7 days to cure. Follow the actual tube's instructions and conditions before loading or exposing the seals.

Use the [Soshine bracket model and original assembly instructions](https://www.printables.com/model/223030-bracket-mount-for-soshine-6w-5v-usb-solar-panel). Newer panels in this build have a substantial waterproof housing on the rear, so the optional printed cover box was omitted.

The bracket was printed in black ASA. Recorded bracket settings were a 0.4 mm nozzle, 0.2 mm layers, four walls and 50% gyroid infill without supports. Treat these as this build's settings, not a substitute for checking your own model and printer profile.

Lay out the battery holder, PCM, board stack, antenna cable and solar wiring before drilling. Leave room to insert USB-C without removing the RAK board. Test the mesh attachment board in the enclosure with the actual nuts and screw ends installed. Wires must reach without tension, and the board must sit flat.

The RAK mounting pattern is asymmetric. Match the base board, not the booster-board holes. Download the [RAK-1W-vZERO1.stl](models/RAK-1W-vZERO1.stl) and read its [dimensions and print notes](models/README.md). Import the STL in millimeters and slice for your own printer; it contains no printer or filament settings.


### Printed bracket parts and panel preparation

Print and dry-fit the parts now, but leave them removable. Complete all hole layout, drilling and hardware checks before applying adhesive/sealant. Keep the solar panel off while working inside the enclosure; [final bracket attachment and sealing](#7-final-bracket-attachment-and-sealing) happen after all test-fitting is complete.

| | |
|---|---|
| [![Layout of the two panel arms, two enclosure-side brackets and printed washers. The small optional cover shown here is omitted for the newer panel.](images/IMG_0946.jpg)](images/IMG_0946.jpg)<br>**1.** Layout of the two panel arms, two enclosure-side brackets and printed washers. The small optional cover shown here is omitted for the newer panel. | [![Identify the panel mounting holes and factory rear electronics housing before assembly. Leave the housing intact.](images/IMG_0947.jpg)](images/IMG_0947.jpg)<br>**2.** Identify the panel mounting holes and factory rear electronics housing before assembly. Leave the housing intact. |
| [![Front view after assembly: four panel fasteners with printed washers beneath their heads.](images/IMG_0949.jpg)](images/IMG_0949.jpg)<br>**3.** Front view after assembly: four panel fasteners with printed washers beneath their heads. | [![Rear view of the solar panel with printed bracket arms, pivot bolts, washers and nuts](images/solar-bracket.jpg)](images/solar-bracket.jpg)<br>**4.** Rear view of the solar panel with printed bracket arms, pivot bolts, washers and nuts. Leave the factory electronics housing intact. |

## 2. Prepare the enclosure

### Drill the antenna's central opening first

Choose the antenna position and check clearance inside the enclosure. Mark the center, drill a pilot hole, then enlarge it gradually to fit the connector barrel. Deburr the opening and remove chips. The central opening must be drilled before the flange can sit in position as a template for its four screw holes.

| | |
|---|---|
| [![Establish the centerline from the enclosure rim. This measurement records this particular layout; check your own internal clearance.](images/IMG_1095.jpg)](images/IMG_1095.jpg)<br>**1.** Establish the centerline from the enclosure rim. This measurement records this particular layout; check your own internal clearance. | [![Check the center position from the other edge before drilling.](images/IMG_1097.jpg)](images/IMG_1097.jpg)<br>**2.** Check the center position from the other edge before drilling. |
| [![Pilot bit and step drill used for gradually opening the plastic wall. Choose the final size for your connector.](images/IMG_1098.jpg)](images/IMG_1098.jpg)<br>**3.** Pilot bit and step drill used for gradually opening the plastic wall. Choose the final size for your connector. | [![Pilot hole at the marked center. Support the enclosure and clear chips as you work.](images/IMG_1099.jpg)](images/IMG_1099.jpg)<br>**4.** Pilot hole at the marked center. Support the enclosure and clear chips as you work. |
| [![Enlarge gradually with the step bit, stopping to check the connector fit.](images/IMG_1100.jpg)](images/IMG_1100.jpg)<br>**5.** Enlarge gradually with the step bit, stopping to check the connector fit. | [![Central opening ready for the actual flange to be used as a screw-hole template.](images/IMG_1102.jpg)](images/IMG_1102.jpg)<br>**6.** Central opening ready for the actual flange to be used as a screw-hole template. |

### Use the flange to mark the four screw holes

With the central opening complete, insert the connector barrel and seat the flange flat against the enclosure. Orient it, secure it temporarily, and use its four holes to mark the screw centers.

![Actual antenna flange taped in position for marking its four screw holes](images/flange-marking.jpg)

*Use the seated flange as the screw-hole template. Remove the flange and pigtail before drilling the four marked holes, then deburr, clear debris and dry-fit the fasteners.*

| | |
|---|---|
| [![Four screw centers transferred from the flange. Remove the cable and flange before drilling.](images/IMG_1104.jpg)](images/IMG_1104.jpg)<br>**7.** Four screw centers transferred from the flange. Remove the cable and flange before drilling. | [![Dry-fit the flange screw, flat washer, lock washer and nut. Check fit and head clearance before sealing.](images/IMG_1106.jpg)](images/IMG_1106.jpg)<br>**8.** Dry-fit the flange screw, flat washer, lock washer and nut. Check fit and head clearance before sealing. |

Prepare the vent opening separately using the Amphenol drawing for the exact vent. **Do not use a vent-hole dimension as the antenna-flange drill size.** Keep the vent membrane clear of sealant and install its sealing components as specified by the manufacturer.

![Exterior view of the installed pressure-equalizing vent](images/vent-installed.jpg)


### Vent opening: layout through installation

| | |
|---|---|
| [![Horizontal layout check for the separate vent opening. Confirm the location against the installed mesh and hardware.](images/IMG_1183.jpg)](images/IMG_1183.jpg)<br>**1.** Horizontal layout check for the separate vent opening. Confirm the location against the installed mesh and hardware. | [![Vertical layout check. Treat the photograph as a placement example, not a universal drilling template.](images/IMG_1184.jpg)](images/IMG_1184.jpg)<br>**2.** Vertical layout check. Treat the photograph as a placement example, not a universal drilling template. |
| [![Vent opening enlarged with the step bit. Use the exact vent drawing to select the finished diameter.](images/IMG_1185.jpg)](images/IMG_1185.jpg)<br>**3.** Vent opening enlarged with the step bit. Use the exact vent drawing to select the finished diameter. | [![Interior view of the vent retaining nut and clearance below the mesh. Confirm the nut and sealing arrangement for your vent.](images/IMG_1186.jpg)](images/IMG_1186.jpg)<br>**4.** Interior view of the vent retaining nut and clearance below the mesh. Confirm the nut and sealing arrangement for your vent. |

## 3. Build the parallel battery holder

1. Remove both cells. Identify and permanently mark the positive and negative rails.
2. Modify the holder so both positive contacts connect together and both negative contacts connect together. A holder originally wired in series must not retain a series bridge.
3. Solder the battery lead to the appropriate rails. Check continuity and check that the rails are not shorted.
4. Connect the holder lead to the PCM's battery-side connection, following the PCM markings. Connect the protected power-side jumper to the RAK battery connection only after verifying polarity.
5. Insulate each soldered joint and exposed connection with suitably sized heat-shrink. Apply heat while cells are absent.
6. Before inserting cells, confirm they are compatible, healthy and at closely matched voltages. Resolve significant voltage differences before connecting cells in parallel.

**Both cells go in the same electrical orientation: positive to the red positive rail and negative to the black negative rail. NOT opposite directions.** Check the actual wiring instead of relying on molded markings from a holder that has been modified.

![Underside of the modified parallel holder](images/parallel-holder.jpg)

Joints need not look perfect, but must be electrically sound, mechanically secure and properly insulated. Solder the holder contacts, not the cells themselves.


### Parallel holder: follow each connection

| | |
|---|---|
| [![Red-side bridge joins the positive contacts. The holder must be empty throughout soldering.](images/IMG_1189.jpg)](images/IMG_1189.jpg)<br>**1.** Red-side bridge joins the positive contacts. The holder must be empty throughout soldering. | [![Black-side bridge joins the negative contacts. Verify the two rails are isolated from each other.](images/IMG_1190.jpg)](images/IMG_1190.jpg)<br>**2.** Black-side bridge joins the negative contacts. Verify the two rails are isolated from each other. |
| [![Red battery lead soldered to the common positive rail. Inspect the joint and check continuity.](images/IMG_1191.jpg)](images/IMG_1191.jpg)<br>**3.** Red battery lead soldered to the common positive rail. Inspect the joint and check continuity. | [![Black battery lead soldered to the common negative rail. Check polarity at the plug before connecting the PCM.](images/IMG_1192.jpg)](images/IMG_1192.jpg)<br>**4.** Black battery lead soldered to the common negative rail. Check polarity at the plug before connecting the PCM. |
| [![PCM battery-side connection and terminal markings before covering. Use the actual labels to identify BATT and PWR ends.](images/IMG_1193.jpg)](images/IMG_1193.jpg)<br>**5.** PCM battery-side connection and terminal markings before covering. Use the actual labels to identify BATT and PWR ends. | [![Empty holder connected through the PCM to the free board-side jumper. Verify polarity and insulation before inserting cells or connecting the RAK.](images/IMG_1203.jpg)](images/IMG_1203.jpg)<br>**6.** Empty holder connected through the PCM to the free board-side jumper. Verify polarity and insulation before inserting cells or connecting the RAK. |

![Heat-shrink insulation on the inline PCM harness](images/pcm-harness.jpg)

Confirm the PCM terminal markings and connections before covering them with insulation. The builder also wrapped the loaded holder lightly with electrical tape for retention; tape does not replace sound contacts, insulation or protection circuitry.

Mount the holder with M2 × 8 mm hardware. This build placed it low on the mesh board without covering its end hole.

## 4. Mount the RAK board

Disconnect all power before removing the booster to reach the base-board mounting hole beneath it. Secure the base to its printed posts and reinstall the booster carefully.

The M2 × 6 mm screw heads used here did not fit beneath the booster at one position, so only three screws were installed. Check your own retention and clearance. A lower-profile screw might resolve the conflict, but this guide does not establish a particular replacement as tested. Do not countersink or modify the PCB to force a screw to fit.

Attach the printed mount to the mesh with M2 × 10 mm screws, washers and nuts. Test-fit the complete assembly again, checking the back of every fastener and access to USB.

With the soldered battery holder and printed RAK mount fastened to the mesh, test-fit the complete attachment board inside the enclosure. Check where the rear nuts and screw ends contact the molded bosses; mark only the bosses that prevent the board from sitting flat. In this build, two interfered with the battery-holder hardware and a third with the printed-mount hardware. Remove the attachment board and electronics before trimming the marked bosses with snips and small pliers. Avoid damaging the enclosure wall, remove all debris, then reinstall and test-fit again. Repeat as needed until the board sits flat and the wiring reaches without tension.


### Remove only the enclosure bosses that interfere

| | |
|---|---|
| [![Remove the attachment board to expose the molded bosses and compare them with the rear fastener positions.](images/IMG_1304.jpg)](images/IMG_1304.jpg)<br>**1.** Remove the attachment board to expose the molded bosses and compare them with the rear fastener positions. | [![Two interfering bosses being reduced with snips. Protect or move nearby wires and avoid cutting the enclosure skin.](images/IMG_1305.jpg)](images/IMG_1305.jpg)<br>**2.** Two interfering bosses being reduced with snips. Protect or move nearby wires and avoid cutting the enclosure skin. |
| [![Small pliers used during removal. Loose chips and rough remnants still require cleanup.](images/IMG_1306.jpg)](images/IMG_1306.jpg)<br>**3.** Small pliers used during removal. Loose chips and rough remnants still require cleanup. | [![Three bosses reduced in total for this layout. Clean the enclosure and test-fit again before installing electronics.](images/IMG_1307.jpg)](images/IMG_1307.jpg)<br>**4.** Three bosses reduced in total for this layout. Clean the enclosure and test-fit again before installing electronics. |

### Board, printed stand and enclosure test-fit

| | |
|---|---|
| [![Board stack and printed mount attached above the empty battery holder](images/IMG_1308-redacted.jpg)](images/IMG_1308-redacted.jpg)<br>**1. Mount to the mesh.** The black printed stand supports the RAK base board above the empty holder. Check all mounting positions before tightening. | [![Alternate angle of the RAK printed stand and its mounting screws](images/IMG_1309-redacted.jpg)](images/IMG_1309-redacted.jpg)<br>**2. Inspect screw clearance.** Check board-to-post screws separately from the mount-to-mesh screws. The booster limits clearance at one board screw. |

[![RAK board and printed mount test-fitted inside the enclosure](images/IMG_1311-redacted.jpg)](images/IMG_1311-redacted.jpg)

**3. Test-fit inside the enclosure.** The holder is empty and wiring is incomplete at this stage. Confirm the mesh sits flat, rear screw ends clear the molded bosses, USB remains accessible, and all wires reach without tension. Remove power before making adjustments.

![Rear of the mesh attachment board showing mounting nuts and washers](images/mount-rear.jpg)

*Projecting screw ends and nuts need clearance from the enclosure's molded bosses. This rear view shows why dry-fitting matters.*

## 5. Prepare the solar wiring

Dry-fit the solar bracket and panel to establish cable length and routing, then leave the panel detached while finishing the internal assembly. Prepare the wiring now; save adhesive/sealant application for the final sealing stage.

### Remove the factory charging connector and unused daisy-chain connector

1. **Disconnect the panel from all electronics and cover its entire face with an opaque material before cutting.** Keep the battery disconnected. Identify both leads before removing anything.
2. **Charging lead:** cut off the factory USB connector/pigtail, leaving enough wire to reach the enclosure and RAK SOLAR input with gentle slack. Retain the panel's factory regulator housing. Use the regulated charging output intended for this connection; do not substitute the barrel/daisy-chain lead. Check output voltage and polarity with a meter against your RAK board's solar-input limits before connecting it.
3. **Unused daisy-chain lead:** cut off the unused barrel connector, leaving enough stub to insulate and seal reliably. Do not cut flush against the factory housing or damage the other lead.
4. **Insulate the unused end and prepare it for final sealing:** keep the exposed conductors separated and individually insulate them with appropriately sized insulating caps or heat-shrink. Do not twist them together or rely on wet sealant alone to prevent a short. At the final sealing stage, seal the insulated cut end and its outer-jacket transition with the black 3M 5200 used in this build to keep water from tracking into the cable.
5. **Plan the curing position:** support this sealed stub along with the solar-panel mount and antenna seals if doing them in the same session. The builder found the sealant extremely runny. See [sealant timing and positioning](#sealant-timing-and-positioning) for the reported 72-hour setting allowance and the manufacturer's longer full-cure guidance.

[![Cutting the unused barrel-style daisy-chain connector from the solar panel lead](images/solar-daisy-chain-cut.jpg)](images/solar-daisy-chain-cut.jpg)

*Cutting the unused barrel/daisy-chain lead; the factory USB connector is visible above. Individually insulate the cut conductors, then seal the end as described above.*

Route the retained charging lead into the enclosure. Verify polarity, place heat-shrink on the wires before soldering, and splice the lead to the correct solar JST pigtail. Shrink insulation over the individual joints, provide strain relief, and reserve the enclosure cable entry for final sealing with 3M 5200 following the same [timing and positioning guidance](#sealant-timing-and-positioning). Keep soldering and heat-gun work away from installed cells.

![Solar pigtail splice with separate heat-shrink sleeves over the two joints](images/solar-splice.jpg)

*Individual sleeves are positioned over each splice; the larger outer sleeve is still above the joints at this stage. Finish shrinking and inspect before applying power.*


### Solar pigtail: solder, inspect and insulate

| | |
|---|---|
| [![Support the solar lead and pigtail with helping hands. Slide heat-shrink onto the wires before joining them.](images/IMG_1198.jpg)](images/IMG_1198.jpg)<br>**1.** Support the solar lead and pigtail with helping hands. Slide heat-shrink onto the wires before joining them. | [![Red conductor splice during soldering. Power remains disconnected.](images/IMG_1197.jpg)](images/IMG_1197.jpg)<br>**2.** Red conductor splice during soldering. Power remains disconnected. |
| [![Both soldered splices visible before insulation. Inspect for stray strands and mechanically weak joints.](images/IMG_1199.jpg)](images/IMG_1199.jpg)<br>**3.** Both soldered splices visible before insulation. Inspect for stray strands and mechanically weak joints. | [![Outer sleeve positioned over the individually insulated splice pair. Finish shrinking and inspect coverage and strain relief.](images/IMG_1201.jpg)](images/IMG_1201.jpg)<br>**4.** Outer sleeve positioned over the individually insulated splice pair. Finish shrinking and inspect coverage and strain relief. |

Route battery cables behind the mesh where practical, without pinching them against the enclosure or screw ends. A neat layout should remain serviceable.

## 6. Test-fit antennas and external mounting hardware

Fit the LoRa antenna to the N-female flange without cross-threading. Follow the connector manufacturer's tightening guidance rather than adding an arbitrary turn with pliers. Connect the labeled BLE antenna to the BLE port.

After all dry-fitting and any underlying sealant curing are complete, wrap the antenna connection with rubber splicing tape **top-to-bottom, then bottom-to-top**. The outer quality electrical-tape layer was recorded as bottom-to-top, then top-to-bottom. Follow each tape's instructions for overlap, stretch and termination; this reported wrapping sequence is not a weather-rating certification.

![Rubber splicing tape around the antenna connector before the outer electrical-tape layer](images/rubber-tape.jpg)

*Rubber layer in progress, with the enclosure lying on its side. Wrap direction refers to the assembly's upright orientation.*


### Antenna wrapping: before and after

| | |
|---|---|
| [![Antenna fitted to the flange before wrapping. The enclosure is lying on its side.](images/IMG_1205.jpg)](images/IMG_1205.jpg)<br>**1.** Antenna fitted to the flange before wrapping. The enclosure is lying on its side. | [![Outer electrical-tape layer over the rubber wrap. Inspect overlap and ends.](images/IMG_1207.jpg)](images/IMG_1207.jpg)<br>**2.** Outer electrical-tape layer over the rubber wrap. Inspect overlap and ends. |

During the final sealing stage, seal the four rear mounting holes and add sealant at the top antenna-flange screws, as done in this build. Keep sealant away from electrical contacts and the vent membrane. Coordinate these applications with the solar-panel mount seal when positioning allows; the builder found the sealant extremely runny. See [sealant timing and positioning](#sealant-timing-and-positioning) for the reported 72-hour setting allowance and the longer full-cure guidance. Follow the exact sealant's instructions for surface preparation and cure under your conditions.

Square U-bolts were used for this installation. Magnets or a purpose-built pole mount may suit another location. Confirm that the bracket, enclosure and mounting surface support the assembly and antenna loads.

![Metal mounting bracket fastened to the rear of the enclosure](images/rear-bracket.jpg)

*Four enclosure fasteners secure the bracket. Seal the rear mounting holes before deployment.*


### External bracket: choose hardware, mark, drill and seal

| | |
|---|---|
| [![Square U-bolts, plates, nuts and washers used for this mounting approach. Choose dimensions for your support.](images/IMG_1315.jpg)](images/IMG_1315.jpg)<br>**1.** Square U-bolts, plates, nuts and washers used for this mounting approach. Choose dimensions for your support. | [![Use the actual U-bolt to mark the metal bracket. Check alignment and edge distance before drilling.](images/IMG_1314.jpg)](images/IMG_1314.jpg)<br>**2.** Use the actual U-bolt to mark the metal bracket. Check alignment and edge distance before drilling. |
| [![Bracket held in a vise after drilling. Some openings overlap existing holes; assess support and deburr rather than treating this as an ideal drilling template.](images/IMG_1349.jpg)](images/IMG_1349.jpg)<br>**3.** Bracket held in a vise after drilling. Some openings overlap existing holes; assess support and deburr rather than treating this as an ideal drilling template. | [![Rear enclosure holes before sealing. Inspect rough edges or damage and confirm washer support before proceeding.](images/IMG_1350.jpg)](images/IMG_1350.jpg)<br>**4.** Rear enclosure holes before sealing. Inspect rough edges or damage and confirm washer support before proceeding. |
| [![Supplemental black sealant around the antenna flange and fastener areas. Follow product cure instructions before exposure.](images/IMG_1352.jpg)](images/IMG_1352.jpg)<br>**5.** Supplemental black sealant around the antenna flange and fastener areas. Follow product cure instructions before exposure. |  |

## 7. Final bracket attachment and sealing

**Test-fit everything first; apply adhesive/sealant at the end.** Confirm the battery holder, RAK mount, rear fasteners, vent, antenna flange, solar brackets and cable routing all fit. Finish drilling and trimming, remove debris, and check that the enclosure closes without pinching wires. Keep power disconnected and remove the electronics and cells for drilling and sealing work.

Use the physical printed brackets to mark the enclosure holes. Dry-fit the **M4 × 16 mm enclosure fasteners** with the actual wall and print thickness; these are separate from the **two 1/4-20 × 2 in pivot bolts** and **four 1/4-20 × 1 in panel bolts**. Confirm washer/nut clearance inside before applying sealant.

Once every fit check is complete, clean and prepare the mating surfaces according to the sealant instructions. Apply black 3M 5200 around the bracket mounting penetrations and mating areas, then bolt the printed brackets to the enclosure. Leave the panel off for fastener access. Coordinate the solar cable entry, insulated unused cable end, rear mounting holes and antenna-flange seals in this same final stage.

| | |
|---|---|
| [![Enclosure hole layout for the printed solar brackets](images/solar-mount-layout.jpg)](images/solar-mount-layout.jpg)<br>**1. Mark and dry-fit first.** Use the actual printed brackets to establish hole positions and verify inside clearance. | [![M4 by 16 millimeter enclosure fastener reference](images/solar-mount-fastener.jpg)](images/solar-mount-fastener.jpg)<br>**2. Check the enclosure fasteners.** M4 × 16 mm hardware was used here. Confirm engagement and clearance with your actual parts. |
| [![Black adhesive sealant applied around the solar bracket mounting holes](images/solar-mount-sealant.jpg)](images/solar-mount-sealant.jpg)<br>**3. Seal after all test-fitting.** Black 3M 5200 around the bracket mounting holes before seating the brackets. Support the enclosure to control runoff. | [![Printed solar brackets bolted to the enclosure with the panel attached](images/solar-mount-bolted.jpg)](images/solar-mount-bolted.jpg)<br>**4. Completed mechanical connection.** Bolt the brackets to the enclosure first, then attach the panel. The pivot bolts connect the printed bracket pieces; separate fasteners secure them to the enclosure. |

### Seal the solar-wire entry hole

During the final sealing stage, apply **black 3M 5200 around the solar panel wire where it passes through the enclosure**. Seal the gap all the way around the cable jacket and enclosure hole so water cannot track inside. Clean and prepare both surfaces according to the tube instructions, leave service slack, and support the cable so it cannot move while the seal cures. Keep sealant off electrical contacts; it does not replace cable strain relief.

[![Black sealant around the solar wire where it enters the enclosure beside the printed bracket](images/solar-wire-entry-seal.jpg)](images/solar-wire-entry-seal.jpg)

*Solar cable-entry sealing beside the printed bracket. Inspect the entire cable-to-enclosure junction for gaps. Follow the [sealant timing and positioning guidance](#sealant-timing-and-positioning), including the 72-hour setting allowance and the manufacturer's longer full-cure requirements, before weather exposure.*

The sealant was extremely runny in this build. Grouping applications can overlap waiting time, but only when every fresh seal can be supported without runoff. Use a drip tray and stage the work if necessary. Allow for the builder's **up-to-72-hour setting window**, while following the manufacturer's longer full-cure requirements in [sealant timing and positioning](#sealant-timing-and-positioning). Do not load fresh adhesive joints by attaching the panel prematurely. After the required cure, fit the panel with its four 1/4-20 × 1 in bolts, check tilt and cable slack, and complete connector wrapping and final inspection.

## 8. Firmware and commissioning

### Finished assembly: interior and exterior

| | |
|---|---|
| [![Assembled repeater interior with two parallel cells and connected wiring](images/IMG_1439-redacted.jpg)](images/IMG_1439-redacted.jpg)<br>**Interior assembly.** Board stack, printed stand, cells, wiring and vent in the enclosure. Verify polarity and connections before powering on. | [![Later interior view with battery retention tape and desiccant on the lid](images/IMG_1446-redacted.jpg)](images/IMG_1446-redacted.jpg)<br>**Closing checks.** Later view showing holder retention tape and a desiccant packet attached to the lid. Check that the lid, packet and cable loop do not pinch wires or obstruct components. Desiccant does not replace weather sealing. |

[![Finished enclosure with sealed antenna connection and square U-bolt bracket](images/finished-exterior.jpg)](images/finished-exterior.jpg)

**Exterior assembly.** Closed enclosure, antenna and square U-bolt mounting arrangement. Check mounting security, cable clearance and cured seals before deployment.

Choose the firmware ecosystem for your intended network:

- **MeshCore:** [source and documentation](https://github.com/meshcore-dev/MeshCore) and [flasher](https://meshcore.io/flasher). Used for the photographed build.
- **Meshtastic:** [WisMesh 1 W hardware documentation](https://meshtastic.org/docs/hardware/devices/rak-wireless/wismesh/1w-booster/) and [open-source firmware](https://github.com/meshtastic/firmware).
- **Reticulum:** [network stack and documentation](https://github.com/markqvist/Reticulum) and [RNode community firmware](https://github.com/Reticulum-Community/RNode_Firmware_CE). Verify board support and plan for the Reticulum host.
- **Other LoRa firmware:** use the project's documented WisBlock target and supported network role.

Select firmware for your exact hardware, including booster support, and follow its current installation instructions. The RAKDAP1 is a recovery/debugging tool; it is not normally required for routine supported USB flashing.

With both antennas connected, verify startup over USB, configure your locally appropriate network parameters and secure administration. Test a battery-only restart, advertisement reception and authorized remote access before mounting the enclosure somewhere difficult to reach.

With MeshCore, this build passed battery-only restart, advertisement reception and remote login checks. The red indicator responded to sunlight in repeated indoor/outdoor checks. That observation alone does not establish a positive daily energy balance. Log battery voltage over comparable times, confirm charging behavior and assess overnight operation before relying on unattended solar service.

## Basic costs

| Purchase | Cost (USD) |
|---|---:|
| Enclosures, solar panels, pigtails and bulk hardware | $104.53 |
| Additional ALFA antenna | $18.97 |
| RAK kits and accessories | $92.00 |
| RAK shipping | $8.31 |
| **Recorded purchasing subtotal** | **$223.81** |

These purchases provided parts for multiple builds, bulk hardware and spare supplies. Some components were already on hand. **This is a purchasing reference, not a final project cost or a per-repeater price.**

## Make the layout your own

Keep the antenna pigtail as short as the layout comfortably permits: shorter cable of the same type generally has less loss. Do not trade sound routing and strain relief for a cable that is too short. A 2-inch lead may work in a different layout; this build used 6 inches.

Measure the actual parts, test-fit repeatedly, and leave access for maintenance. This is a record of one build and an invitation to develop your own arrangement, not a claim that every part combination will fit unchanged.

## Community and licensing

Feel free to get creative. The author welcomes your notes, corrections, and alternative approaches. If something in this document is unclear, wrong, or could benefit from another angle—add it. This is a way to inspire you to create your own version, not a set-in-stone build.

The owner's intent is for this documentation and its improvements to serve the community, with no exclusive ownership claimed over the shared build approach. No formal license has been selected for this guide or its changes. This statement does not remove anyone else's rights in their photographs, designs, software or contributions. Third-party resources retain their own licenses and terms.

## References

- [RAK starter kit](https://store.rakwireless.com/products/meshtastic-1w-lora-booster-kit-rak3401?variant=46639158689990)
- [RAK3401 documentation](https://docs.rakwireless.com/product-categories/wisblock/rak3401/overview/)
- [Original Soshine bracket model](https://www.printables.com/model/223030-bracket-mount-for-soshine-6w-5v-usb-solar-panel)
- [MeshCore source](https://github.com/meshcore-dev/MeshCore)
- [MeshCore flasher](https://meshcore.io/flasher)
