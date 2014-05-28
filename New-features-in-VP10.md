# New features in VP10

## New scripting features

### Getting all currently active balls

The new global script function `GetBalls()` returns an array containing all balls which currently exist on the table. This can be useful for scripting the ball rolling sound, for instance.

### Getting all table elements

The new global script function `GetElements()´ returns an array containing all elements which were placed on the table in the editor. This can be used to preprocess objects based on their name or type, for instance.

```vb
Dim e
For Each e in GetElements()
	If TypeName(e) = "Wall" Then
		If e.Transparent Then e.Opacity = 100 End If
	End If
Next
```
