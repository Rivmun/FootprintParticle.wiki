# What is FootprintParticle
Footprint Particle is a VFX mod about footprint that make Minecraft world more interactivity --On feels at least.
It's will generate some particle on sand, dirt, snow when a living mob walking on them. That's tell you these mob *actually* walking through and these blocks is *true*. They're not a plastic model part as vanilla experience says.

# What block should footprint gen?
A block meets all condition below will let footprint gen:
- Opaque
- Hardness smaller than 0.7
Specially, if the block is lists in Block Applied, it will ignore these conditions.

# What mob should footprint gen?
Technically, all mob who belongs LivingEntity should gen, but we have more condition, see below.

# When should footprint gen?
We need a block and a mob, then:
- Mob is not sneaking or submerging in water
- Mob is moving, jumping or landing.