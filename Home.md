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

Now maybe you want to have a camera control and can look side to side. No problem. 
We will make the camera movement dependent on the mouse movement in the x and y axes.
We create variables who describe angle and we are going to use `Quaterion.Euler` function. 
This function takes 3 variables corresponding to the three axes (x, y, z). We want to look side to side only in x axis so the other two we are set on 0.

```
float cameraAngle = 0f;
cameraAngle += Input.GetAxis(„Mouse X”);
var quaterion = Quaterion.Euler(0, cameraAngle, 0);
var position = ObjectToTrack.position + ObjectToTrack.rotation * quaterion * Delta;
transform.rotation *= Quaterion.Eurler(-10f, 0, 0);
```

### Twisting the ship and more realistic movement
We need to create two variables. The first will determine in degrees how much the ship can turn. The second one will be about the actual turn of the ship.
Now in update function we are create section who is responsible for actual swing of the ship.
Now we can assign this swing to rigidbody component using `Rigidbody.rotation`.
So that the Quaternion is in relation to the object, and not to the world, we will make an assignment with multiplication.
We don't want to make ship swing dependent on time so we multiply current angle by time that has passed since last frame. 
The quaternion is ALWAYS to the left side of the multiplication and the vector is to the right side! 

```
public float MaxAngle = 30f;
float CurrentAngle = 0;
var targetAngle = 0;

if(Input.GetKey(KeyCode(A))
	targetAngle = -MaxAngle;
if(Input.GetKey(KeyCode(D))
	targetAngle = MaxAngle;
CurrentAngle = Mathf.Lerp(CurrentAngle, targetAngle, Time.deltaTime / 2f);

rigidbody.rotation *= Quaterion.Euler(Vector3.up * CurrentAngle * Time.deltaTime);
rigidbody.velocity = rigidbody.rotation * Vector3.forward * CurrentSpeed;
```
Because our ship is built for many elements we must create new `empty object` and place all the pieces of the ship in its center. Now we can move this object and the entire ship will move with it! 
Now we can rotate this object and imitate moveing ship in the ocean. Use `localRotation` because it uses an object reference, this means that such an object will also be affected by the movement of the ship.

```
public Transform ShipModel;
var rotationX = Mathf.Sin(Time.timeSinceLevelLoad) * 2f;  //*2 powiększamy zakres ruchu
var ratationZ = -CurrentAngle / 2f;
ShipModel.localRotation = Quaterion.Euler(rotationX, 0, rotationZ);
```

### Shooting Bullets 
xxx

 