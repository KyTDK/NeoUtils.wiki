The version manager enables developers to easily assign either NMS classes or classes using volatile code that doesn't work on all versions of spigot.
First, you must create your version modules, this could either be for all versions from version 1.8 up to the latest mc version. This other option is to use NeoUtils legacy option, where a rule is set on which version to serve.

After creating your modules, you may choose to use the legacy option.
```java
new Versioning.VersioningBuilder("items")
    .addClass(Versions.vLEGACY.toString(), WrapperLEGACY.class)
    .addClass(Versions.vNONLEGACY.toString(), WrapperNONLEGACY.class)
    .setLegacyFunction((ver) -> !isUpToDate(ver, "1_13_R1"))
    .build()
    .register();
```
Here the legacy function has defined the legacy class to be anything under 1_13_R1 and nonlegacy anything greater than 1_13_R1.

The other option is to map all versions, here is an example taken directly from NeoUtils internal mappings.
```java
        new Versioning.VersioningBuilder("worlds")
                .addClass(Versions.v1_8_R1.toString(), WorldWrapper1_8_R1.class)
                .addClass(Versions.v1_8_R2.toString(), WorldWrapper1_8_R2.class)
                .addClass(Versions.v1_8_R3.toString(), WorldWrapper1_8_R3.class)
                .addClass(Versions.v1_9_R1.toString(), WorldWrapper1_9_R1.class)
                .addClass(Versions.v1_9_R2.toString(), WorldWrapper1_9_R2.class)
                .addClass(Versions.v1_10_R1.toString(), WorldWrapper1_10_R1.class)
                .addClass(Versions.v1_11_R1.toString(), WorldWrapper1_11_R1.class)
                .addClass(Versions.v1_12_R1.toString(), WorldWrapper1_12_R1.class)
                .addClass(Versions.v1_13_R1.toString(), WorldWrapper1_13_R1.class)
                .addClass(Versions.v1_14_R1.toString(), WorldWrapper1_14_R1.class)
                .addClass(Versions.v1_14_4_R1.toString(), WorldWrapper1_14_4_R1.class)
                .addClass(Versions.v1_15_R1.toString(), WorldWrapper1_15_R1.class)
                .addClass(Versions.v1_16_R1.toString(), WorldWrapper1_16_R1.class)
                .addClass(Versions.v1_16_R2.toString(), WorldWrapper1_16_R2.class)
                .addClass(Versions.v1_16_R3.toString(), WorldWrapper1_16_R3.class)
                .addClass(Versions.v1_17_R1.toString(), WorldWrapper1_17_R1.class)
                .addClass(Versions.v1_17_1_R1.toString(), WorldWrapper1_17_1_R1.class)
                .addClass(Versions.v1_18_R1.toString(), WorldWrapper1_18_R1.class)
                .addClass(Versions.v1_18_R2.toString(), WorldWrapper1_18_R2.class)
                .addClass(Versions.v1_19_R1.toString(), WorldWrapper1_19_R1.class)
                .addClass(Versions.v1_19_1_R1.toString(), WorldWrapper1_19_1_R1.class)
                .addClass(Versions.v1_19_2_R1.toString(), WorldWrapper1_19_2_R1.class)
                .build()
                .register();
        internalVersions = new VersionMatcher(getManagers().getVersionManager()).matchAll();
```
The last line of code matches all versions, meaning you can do `internalVersions.get("worlds").whatever()`