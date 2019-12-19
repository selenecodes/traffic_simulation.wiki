# Classes
```python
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
	this.rb  =  GetComponent<Rigidbody>();

	this.road  =  GameObject.FindGameObjectWithTag("road").GetComponent<Road>();
	this.initialSpeed  =  CalculateInitialSpeed(this.road.maxSpeed);

	Vector3 initialVelocity =  new  Vector3((float) -this.initialSpeed, 0, 0);
	this.rb.velocity  =  initialVelocity;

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