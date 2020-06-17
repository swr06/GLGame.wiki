# Here are the steps to creating a basic Game using GLGame

You need to inherit from the ``Game`` class to handle events and updates. It is done like this : 

`class DemoGame : public Game`
  `{`
        `public:`
	`DemoGame()`
	`{`
                `// This is manditory`
		`Init(800, 600, true, "GLGame Platformer Demo V01", false);`
	`}`

 	`void OnEvent(Event e) override`
	`{`
		`// Handle the events however you want`
	`}`
`};`

# Note : 

``Textures`` and ``Backgrounds`` can only be created after the Game is constructed. In the same fashion, ``Shaders`` need to be compiled after the ``Init()`` function is called and the Game is constructed