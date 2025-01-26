# NetworkGameObjects

In order to identify gameobjects across clients, gameobjects instantiated using a UnityConnection's `Spawn(prefab)` method will have a `NetworkGameObject` component attached to the root gameobject of the prefab. This component will be assigned a `GameObjectId` which uniquely identifies it, and can be used to find the object using either the UnityConnection's `GetGameObject()`, or the generic object map of the OwlTree Connection it wraps.

```cs
GameObjectId id = new GameObjectId(1);

NetworkGameObject obj = unityConnection.GetGameObject(id);

Connection connection = unityConnection.Connection;
NetworkGameObject obj = connection.Maps.Get(id);
```

