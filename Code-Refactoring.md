[Refactor] Each class derived from Manifestation (e.g. Connnector, Strut and Panel) should have its own overriden "getProperties(Symmetry symmetryContext)" method instead of the DocumentModel class having to know about the properties of each subclasses. This would also be used by the proposed properties grid listed below and make for a cleaner API.

[Refactor] Clean up various code to satisfy (not ignore) compiler warnings. (e.g. Use the more specific List<Type> classes instead of plain List<> collections.)

[Refactor] Would it speed the startup at all or otherwise make sense if Java3dSceneGraph waits to construct the 'frameLabels' member until the first time it's used (enableFrameLabels just checks if it's null first). It may never be used so why create it up front? This would be an even more important pattern if other similar "guide" frames are added as in other feature requests.

[Refactor] Upgrade from Antlr 2.7.2 to current version 4.5.

[Refactor] Remove comments and all extra whitespace (or otherwise precompile) all of the embedded scripts used by ScriptedShape class to draw connectors.

[Refactor] Consider build-time pre-compiling and/or run-time caching the connector and strut script program objects instead of recompiling the resources repeatedly at run time.

[Refactor] com.vzome.core.zomic.program.Anything interface should be renamed to something more specific and descriptive like ZomicCommand or ZomicToken. It could also be broken down into a more globally reusable interface such as ICollectErrors

[Refactor] Should we move vzome-core PrintVisitor from src/main/java to src/test/java
