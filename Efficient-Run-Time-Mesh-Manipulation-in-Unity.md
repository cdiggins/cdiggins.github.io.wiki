An interesting problem for Unity is how to update a mesh at run-time efficiently.

There are many threads related to this, here are a couple:
* https://forum.unity.com/threads/allow-setting-mesh-arrays-with-nativearrays.536736/#post-3542330
* https://forum.unity.com/threads/nativearray-and-mesh.522951/#post-3839548

Perhaps the simplest approach would be to elaborate from an elegant toolkit for defining and combining run-time deformers called [Deformer]( https://github.com/keenanwoodall/Deform). Their wiki article on [creating a custom deformer](https://github.com/keenanwoodall/Deform/wiki/Creating-A-Custom-Deformer) shows how it uses the unity [ECS Job system](https://docs.unity3d.com/Packages/com.unity.entities@0.17/manual/ecs_generic_jobs.html) and optionally the [Burst compiler](https://docs.unity3d.com/Packages/com.unity.burst@1.6/manual/index.html)

For more resources on the Unity Job System and Burst see:
* [Examples of Job System](https://github.com/stella3d/job-system-cookbook)
* [Firefly: ECS + Burst Demo for Cool Geometry Effects](https://github.com/keijiro/Firefly)
* [Recent Burst Compiler Documentation](https://docs.unity3d.com/Packages/com.unity.burst@1.6/manual/index.html)
* [Mesh API Reference](https://docs.unity3d.com/ScriptReference/Mesh.html)
* [Unity Mathematics library for Burst](https://github.com/Unity-Technologies/Unity.Mathematics)
* [Unity gltFast library](https://github.com/atteneder/glTFast/tree/main/Runtime/Scripts), for efficient run-time asset serialization from GLTF in Unity
* [Vertex Animation Demo](https://github.com/keijiro/VertexAnimationJob)

There are a lot of caveats w.r.t. using C# in Unity when using the Burst compiler and the ECS job system. It would be nice to be able to write more idiomatic and modern C#. 

I hope that I can find a way to abstract those details away. Today Modern Unity supports [.NET Standard 2.1](https://docs.unity3d.com/2021.2/Documentation/Manual/dotnetProfileSupport.html) which offers [Span](https://devblogs.microsoft.com/dotnet/announcing-net-standard-2-1/). 

I suspect that a code transformation step may be inevitable. Burst does not know anything about C# intrinsics and is hard-coded to a particular math library. This may be a good first task for the [Plato programming language](https://github.com/cdiggins/plato).