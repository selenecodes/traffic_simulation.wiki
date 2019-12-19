# Classes
```c#
class  Car()
```
Create an agent and set it up for Proximal Policy Optimization

**Source Code:** [From Github with :heart: - Car.cs](https://github.com/selenecodes/traffic_simulation/blob/master/Assets/Scripts/Car.cs)

## Class variables
```c#
[System.NonSerialized]
public  int  lane;
```
<hr>

```c#
private RigidBody rb;
```
<hr>

```c#
private Road road;
```
<hr>

```c#
private double initialSpeed;
```
<hr>

```c#
private bool finishedCourse = false;
```
<hr>

## Methods
### `void Start()`
This function will be run at the start of the script call

<details class="source"><summary>Source code</summary>

```c#
void  Start()
{
	this.rb = GetComponent<Rigidbody>();

	this.road = GameObject.FindGameObjectWithTag("road").GetComponent<Road>();
	this.initialSpeed = CalculateInitialSpeed(this.road.maxSpeed);

	Vector3 initialVelocity = new  Vector3((float) -this.initialSpeed, 0, 0);
	this.rb.velocity = initialVelocity;

	InvokeRepeating("logCarSpeed", 1,1);
}
```
</details>

---
### `void logCarSpeed()`
Log the car speed by adding it to an array on `Road`

<details class="source"><summary>Source code</summary>

```c#
void logCarSpeed() {
	if (!this.finishedCourse) {
		this.road.carSpeeds.Add(this.rb.velocity.magnitude);
	}
}
```
</details>
---

### `void FixedUpdate()`

Frame-rate independent  [MonoBehaviour.FixedUpdate](https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html)  message for physics calculations.
[MonoBehaviour.FixedUpdate](https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html)  has the frequency of the physics system;

#### **See [docs.unity3d.com]([https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html](https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html)) for more info**

#### Notes:
- `distance -1`: A distance that is in it's initial value which either means that a car isn't in front or that other cars don't exist.

<details class="source"><summary>Source code</summary>

```c#
void  FixedUpdate()
{
	if (!finishedCourse && this.rb.position.x <= (this.road.transform.position.x - (this.road.transform.localScale.x * 5))) {
		this.finishedCourse  =  true;
		this.road.carsFinishedTrack++;

		Vector3 initialVelocity = new Vector3((float)-this.initialSpeed, 0, 0);
		this.rb.velocity = initialVelocity;
		
		if (this.road.carsFinishedTrack == this.road.carCount) {
			this.road.saveData();
		}
	}

	int carCount = GameObject.FindGameObjectsWithTag("car").Length;

	if (carCount > 1 && !finishedCourse) {
		float closestCarDistance = getClosestCarDistance();

		// !Note distance -1 means it's unset
		if (closestCarDistance != -1) {
			float brakingForce = CalculateVelocity(closestCarDistance);
			Vector3 velo = this.rb.velocity;
			
			this.rb.velocity = new Vector3(velo.x + brakingForce, 0, velo.z);
		} else {
			Vector3 initialVelocity = new Vector3((float)-this.initialSpeed, 0, 0);
			this.rb.velocity = initialVelocity;
		}
	}
}
```
</details>