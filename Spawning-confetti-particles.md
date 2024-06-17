## On the client
```java
level.addParticle(
    Confetti.CONFETTI,
    overrideLimiter,

    posX,
    posY,
    posZ,

    velX,
    velY
);

```

## On the server
```java
ServerPlayNetworking.send(player, new ExtendedParticlePacket(posDist, velDist, count, overrideLimiter, Confetti.CONFETTI));
```
