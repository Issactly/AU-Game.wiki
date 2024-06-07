**Ok heres the big ole chunk of code (c#)**
```
extends CharacterBody2D

@export var move_speed: float = 100
@export var starting_direction : Vector2 = Vector2 (0, 1)

#parameters/idle/blend_position

@onready var animation_tree = $AnimationTree
@onready var state_machine = animation_tree.get("parameters/playback")

func _ready():
	update_animation_parameters(starting_direction)

func _physics_process(_delta):
	var input_direction = Vector2(
		Input.get_action_strength("right") - Input.get_action_strength("left"),
		Input.get_action_strength("down") - Input.get_action_strength("up")
	).normalized()
	
	update_animation_parameters(input_direction)

#update velocity
	velocity = input_direction * move_speed
#move n slide func uses velocity of char body to move char on map
	move_and_slide()
	
	
	pick_new_state()

func update_animation_parameters(move_input : Vector2):
	#dont change animation parameters if no move input
	if(move_input != Vector2.ZERO):
		animation_tree.set("parameters/walk/blend_position", move_input)
		animation_tree.set("parameters/idle/blend_position", move_input)

#chose new state based on whats happening with player
func pick_new_state():
	if(velocity != Vector2.ZERO):
		state_machine.travel("walk")
	else:
		state_machine.travel("idle")
```

Im gonna break it down piece by piece and try to reexplain it to solidify my understanding


```
extends CharacterBody2D

@export var move_speed: float = 100
@export var starting_direction : Vector2 = Vector2 (0, 1)
```
What I think this does is attach the script to CharacterBody2D

Sets the variables move speed to 100

And places the character facing forward (down bc its backwards on the grid)
