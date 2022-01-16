## 1. Tile rotation
First we must create empty object and inside we are going to place 2x tile, front and back. One of this tile side must be a little closer so change transform.position.z. Next in script we create bool variable who will describe if tile is fron or back to us. 
```
public bool Active = false;
```
Create variable rotation who will depending on Active state set correct tile position and rotate tile in y axis.
```
var rotation = Active ? Vector3.zero : Vector3.up * 180f;
transform rotation = Quaterion.Euler(rotation);
```
Now we must take this code and put it inside function becuase we are going to use it in start function to check in what state is our tile
```
Quaterion GetTargetRotation() {
     var rotation = Active ? Vector3.zero : Vector3.up * 180f;
     return Quaterion.Euler(rotation);
}

void Start() {
     transform.rotation = GetTargetRotation();
}
```
Now in update function we are taking actual tile rotation and we attribute it to actual tile state
```
var targetRotation = GetTargetRotation();
transform.rotation = targetRotation();
```
To create animation of tile rotation we are going to use Lerp method and put inside it targetRotation result
```
transform.rotation = Quaterion.Lerp(transform.rotation, targetRotation, Time.deltaTime * 5f);
```

## 2. Generator Planszy
