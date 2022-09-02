### <img align="right" width="150" src="https://user-images.githubusercontent.com/19890545/147574976-97120058-08c8-4969-ab72-b5db18571635.png" alt="mizu" title="mizu" /> Mizu Wiki
Help when using Mizu and other useful info.

#### Contents

- [Automatic binding of system dependencies](#-automatic-binding-of-system-dependencies)

### <a href="#contents"><img src="https://user-images.githubusercontent.com/19890545/150034365-6561ab71-5cb4-466f-996c-ae4204ef7c12.png" alt="back" title="back" width="16px"/></a> Automatic binding of system dependencies

Mizu automatically binds all exported structure fields to be used as systems (embedded fields also count). You can control this behavior. If you want to use some of the fields for internal calculation, make them private.

```go
type Rendering struct {
        // Will be linked to the current entity when iterating
        *component.Position
        *component.Velocity

        // Will not be used, you can do with it what you want
	offscreen *ebiten.Image
}

func (r *Rendering) Update(w engine.World) {...}
func (r *Rendering) Draw(w engine.World, screen *ebiten.Image) {...}

```

