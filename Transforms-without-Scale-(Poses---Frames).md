The concept of a class that represents just position (as a Vector3) and orientation (as a Vector4/Quaternion) is called a Pose in several libraries including [Unity](https://docs.unity3d.com/ScriptReference/Pose.html), and a Frame in the [Geometry3Sharp library](https://github.com/gradientspace/geometry3Sharp). In [Math3D](https://github.com/vimaec/math3d) it is unfortunately called a Transform, which causes some problems. 

In general working with this kind of struct can be significantly more efficient and less error prone than using Matrices. 

* Digital Rune Math Game Libraries: https://digitalrune.github.io/DigitalRune-Documentation/html/d995ee69-0650-4993-babd-1cdb1fd8fd7a.htm
* I think the term Frame comes from the concept of an offset + normal vectors: https://en.wikipedia.org/wiki/Moving_frame
