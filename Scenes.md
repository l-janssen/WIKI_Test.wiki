# Basic Overview
Scenes are a collection of Entities which are associated with components

# Entities
Entities are wrappers around [Entt](https://github.com/skypjack/entt). In the engine a distinction is made between the serialized entity and the runtime entity. Any referencing of entity happens via the serialized entity (using it's generated UUID) which is mapped onto a runtime instantiation. This decision was made to ensure inter entity dependencies will be handled gracefully between application instances

# Scenes
A scene as has been mentioned before is a collection of Entities. The scene is responsible for handling any changes in entities and putting altered or newly added data through to the proper subsystems. A scene update works as follows:

* First any entities with a DirtyComponent get updated by querying the set bits in the Flags member of this component
* Secondly any entities with changing in either their MeshReferenceComponent or MeshRendererComponent get altered by grabbing the RenderableID retrieved from the renderer and pushing the newly made changes to the Renderer
