Sentry busters are stored in *configs\bwrr\buster*.

## Settings

* **name**

The sentry buster's name.

* **health**

The sentry buster's health.

* **scale**

* **explosion_radius**

The sentry buster's explosion radius.

The sentry buster's scale.

* **robotattributes**

Same as [robot templates](https://github.com/caxanga334/tf-bewithrobots-redux/wiki/Robot-Template-Guide).

* **playerattributes**

List of TF2 attributes to be added to the player.

## Example

```
"BusterTemplate"
{
	"name" "Sentry Buster"
	"health" "2500"
	"scale" "1.75"
        "explosion_radius" "300.0"
	"robotattributes" "nobomb"
	"playerattributes"
	{
		"move speed bonus" "1.45"
		"damage force reduction" "0.5"
		"airblast vulnerability multiplier" "0.5"
		"override footstep sound set" "7"
		"cannot be backstabbed" "1.0"
		"no_jump" "1.0"
		"no_duck" "1.0"
	}
}
```