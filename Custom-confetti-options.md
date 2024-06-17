### Setting Up Custom Confetti Particles

#### Step 1: Mod Initializer

First, register your custom particle type in your `ModInitializer` class.

```java
public class MyModInitializer implements ModInitializer {
    public static final String MOD_ID = "my_mod_id";
    public static final SimpleParticleType MY_CONFETTI = FabricParticleTypes.simple();

    @Override
    public void onInitialize() {
        Registry.register(BuiltInRegistries.PARTICLE_TYPE, identifier("my_confetti"), MY_CONFETTI);
    }

    public static Identifier identifier(String path) {
        return new Identifier(MOD_ID, path);
    }
}
```

#### Step 2: Client Mod Initializer

Next, register the particles on the client side and specify custom settings such as colors and gravity.

```java
public class MyClientModInitializer implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        var myConfettiOptions = new ConfettiOptions.Builder()
            .setColorSupplier(() -> {
                float[][] colors = {
                    {1.0f, 0.0f, 0.24f},
                    {1.0f, 0.5f, 0.0f},
                    {1.0f, 1.0f, 0.0f},
                    {0.0f, 0.5f, 0.0f},
                    {0.0f, 0.0f, 1.0f},
                    {0.29f, 0.0f, 0.51f}
                };

                return colors[new Random().nextInt(colors.length)];
            })
            .setGravity(-0.02f)
            .build();

        ParticleFactoryRegistry.getInstance().register(MyModInitializer.MY_CONFETTI, ConfettiParticle.Provider.customProvider(myConfettiOptions));
    }
}
```

#### Step 3: Define Textures

Specify the textures to use for your custom confetti particles in a JSON file:

**`resources/assets/my_mod_id/particles/my_confetti.json`**

```json
{
  "textures": [
    "minecraft:glitter_5",
    "minecraft:glitter_4",
    "minecraft:glitter_3",
    "minecraft:glitter_2",
    "minecraft:glitter_1"
  ]
}
```

## Additional Notes
- Mappings: This example uses Mojang mappings (official mappings) and not Yarn mappings. Ensure compatibility with your development environment.
- Ensure that custom textures are registered and included in the sprite atlas. For details on registering custom textures, refer to [FabricMC's documentation](https://fabricmc.net/wiki/tutorial:particles#client-side_register).