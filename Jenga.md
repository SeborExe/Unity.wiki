## 1. Camera movement restriction
Camera will be moving on the semi-sphere so we must create two variables who will store information about axes and third with distance information.
```
float AxisX;
float AxixY;
public float distance = 30f;
```
Now we can take actuall info about mouse movement
```
float deltaX = Input.GetAxis(„Mouse X”);
float deltaY = Input.GetAxix(„Mouse Y”);
```
Add this info to mouse coordinates with speed variable.
```
AxisX += deltaY * speed;
AxisY += deltaX * speed;
```
Then we should calculate the new camera position. First, we will create an upward-pointing vector equal to the length of distance, then we will start to move it accordingly using a Quaterion made up of the variables AxisX and AxisY. And we must be sure that camera look on the center of screen.
```
transform.position = Quaterion.Euler(AxisX, AxisY, 0) * Vector3.up * distance;
transform.LookAt(Vector3.up * 5f);
```
Camera should move only when player has pushed correct mouse button. Well create `if` statement. Full code you should placed in function:
```
if (Input.GetMouseButton(1))
     SetCameraPosition();
```
If you want to limit camera movement "up-down" you should create if statement with axis limiter. The second way is to use `Mathf.Clamp` function. First param in this function is actual value, second is minimum value and third is maximum value.
```
if (AxisX > 0) AxisX = 0;
if (AxisX < -80f) AxisX = -90f;
//or
AxisX = Mathf.Clamp(AxisX, -85f, 0f);
```

## 2. Block physics

