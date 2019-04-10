# Create a "patch bay" for routing in and out of effects

### 1. Create or repurpose **two sound sources** as inputs to the patch bay.
  * These are synthetic sound sources, or otherwised self-contained in a synth, i.e. no live input, but can play a buffer.
  * Make one sound that is continuous in nature, another that is impulsive (a dynamic envelope)
  * Make sure there is at least one modulatable parameter in each sound source (i.e. frequency, bandwidth, etc)
  * Both sound sources are mono.

### 2. Create or repurpose **three sound processing effects**.
  * The effects will produce sound only when sound is routed into it.
  * These effects should be mono input.
  * Example: a delay or simple reverb, resonant filter bank, distortion.
  * Each effect should have one modulatable parameter.

### 3. Create a `SynthDef` that simply reads an input and routes it to an output.
  * The input and output bus numbers should be arguments to the `SynthDef`, and so can be changed on-the-fly.

### 4. Set up a node structure that uses the **router** synths created in step (3) to connect the sound **sources** to the **effects**, as well as both the **effects** and **sources** to a specific hardware output.
  * Making the output bus/number a synth parameter means you'll be able to switch which sources goes to which effect. I.e. be able to send any source to any effect or output, and send any effect to any output.

## Bonus steps
### 5. Once you have a handle on (4), try to also route the output of one **effect** into the input of another **effect**.

### 6. Modify your **source** and **effect** synths to have two outputs: a "dry" send (intended for routing to hardware outputs directly) and a "wet" send (intended for routing to an effect), with separate amplitude controls for each send.
  - Alternatively, you could combine the gains on the dry/wet sends into a single dry/wet ratio parameter.

## Related concepts
These concepts will be relevant to getting this to work properly and most efficiently. Depending on how far you make it with the above steps, we'll discuss these concepts to get the most compact and flexible structure we can out of the patchbay network.
- Node order
- Audio busses (`CtkAudio`)
- Groups (`CtkGroup`); you will find node order much more manageable through the use of groups, as the number of synths/nodes increases.