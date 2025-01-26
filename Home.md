# OwlTree Unity Add-On

Add-on that provides OwlTree support for Unity. This includes the latest OwlTree version,
as well as other add-ons that will provide extra utility within Unity.

OwlTree is a framework which exists outside of Unity. Read the primary framework documentation [here](https://github.com/CaptainToTo/owl-tree/wiki) to gain a better understanding of the full suite of tools available to you.

## Set-Up

To add OwlTree to your Unity project, download the latest unity package [here](https://github.com/CaptainToTo/owl-tree-unity/releases/download/v0.2.0/OwlTree-Unity-v0.2.0.unitypackage), and import it into your project.

Thats It!

## Making A Connection

OwlTree.Unity's primary interface is the `UnityConnection` component. To start off create a new empty gameobject, and attach a `UnityConnection` to it, then make it a prefab. 

![unityconnection](https://github.com/user-attachments/assets/3379e4fe-310c-42d6-a74c-5a85d981ef69)

Then, right click on the Project/File Explorer window
and select Create > OwlTree > ConnectionArgs. This scriptable object contains arguments that will
be used configure a connection. Open the "verbosity" option, and enable "Client Events", "Connection Attempts", and
"Exceptions".

![connection-args](https://github.com/user-attachments/assets/a9f0ec85-66f6-4085-be02-f0b5804b6825)

Next, make a new script called `ConnectionRunner` and attach it to the Connection prefab. Put the following code:

```cs
using OwlTree.Unity;
using UnityEngine;

public class ConnectionRunner : MonoBehaviour
{
    [SerializeField] ConnectionArgs args;

    void Awake()
    {
        var connection = GetComponent<UnityConnection>();
        connection.Connect(args.GetArgs());
    }
}
```

Currently, the connection is configured to behave as a client, meaning you'll need a server to connect to.

For local testing, OwlTree provides a simple relay server you can download from [here](https://github.com/CaptainToTo/owl-tree/releases/download/v0.2.0/SimpleRelayServer-v0.2.0.zip). This is a separate C#
program that runs on the .NET runtime. You can start the server by opening a terminal in the server project folder,
and running:

```
> dotnet run
```

You can learn more about how to use the relay server from its documentation.

You can press play in the Unity editor, and the follow messages should appear in the console:

![connection-logs](https://github.com/user-attachments/assets/c74bc39f-8b78-478a-ad44-4b37e57e6903)

This shows your Unity client successfully connected to your relay server.

## Examples

You can view an example project using OwlTree in Unity [here](https://github.com/CaptainToTo/Farming-With-Friends-2). 
This is relayed peer-to-peer farming game.
