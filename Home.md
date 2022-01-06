# Welcome to the Unity knowledge collection! 
You can find here every thing what you probably need in your journy in unity.  
Below in points I show scripts examples and explanations to different things what i done i my games. 
When i'm creating, a new game and i need some feature first i'm looking here beacuse maybe i done this earlier and why should I reinvent the wheel?
## 1. Soft and realistic ship movement with camera script  
If you want to have control over the object you should give him a rigidbody component with IsKinematic option checked and uncheck UseGravity. 
In Script first you must find Rigidbody component and assign it to a variable (This is not necessary, but it will increase the readability of the code). 
 
Next you can create variables to min, max and current Speed. Use rigidbody option named velocity to give object speed.
  
You have to assign him Vector3 with the correct direction and multiply him by current speed, where this speed is changed over timeis and and it depends on whether the player presses the appropriate button.

```
var rigidbody = GetComponent<Rigidbody>();
public float MinSpeed = 2f;
public float MaxSpeed = 10f;
float Current Speed; 
rigidbody.velocity = Vector3.forward * CurentSpeed;
var targetSpeed = Input.GetKey(KeyCode.W) ? MaxSpeed : MinSpeed;
Current Speed = Mathf.Lerp(CurrentSpeed, targetSpeed, Time.deltaTime);
```

### camera
First create a public Transform variable and assign an object to it that will be tracked. In Unity inspector you need to take an object such as a player and put it in a script field.   
Now camera is inside the tracked object. Create a Vector3 variable. we will assign an offset to it.

```
public Transform ObjectToTrack;
public Vector3 Delta;
var position = ObjectToTrack.position + Delta;
transform.position = position;
```

Okey now when object is rotating camera only look forward. We need to add tracked object rotation to camera position and use transform function `LookAt` to track objet overtime. 

```
var position = ObjectToTrack.position + ObjectToTrack.rotation * Delta;
transform.LookAt(ObjectToTrack);
```

xxx