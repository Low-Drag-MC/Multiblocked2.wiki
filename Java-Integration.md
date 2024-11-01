# Import Multiblocked2
You can find the latest version from our [maven](https://maven.firstdarkdev.xyz/#/snapshots/com/lowdragmc).
```gradle
repositories{
    maven {
        name "firstdarkdev"
        url "https://maven.firstdarkdev.xyz/snapshots"
    }
}

dependencies {
    implementation fg.deobf("com.lowdragmc.ldlib:ldlib-forge-{minecraft_version}:{latest_version}") { transitive = false }
    implementation fg.deobf("com.lowdragmc.multiblocked2:Multiblocked2:{minecraft_version}-{latest_version}") { transitive = false }
}
```

# How to create/register machine?
Multiblocked2 provides a Forge event for registries.
