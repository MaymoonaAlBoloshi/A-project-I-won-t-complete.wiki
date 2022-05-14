## TODO
[# issue 1 create the menu screen](https://github.com/MaymoonaAlBoloshi/A-project-I-won-t-complete/issues/1)
## Notes
### Clicking stuff:
I have an image that is supposed to be my button that will onClick change the scene. here is the snipped on how to listen to click event
```Javascript
 this.add.image(window.innerWidth + 120, 450, 'start-btn')
      .setInteractive()
      .on(Phaser.Input.Events.GAMEOBJECT_POINTER_DOWN, () => { console.log('pressed') })
```
it's weird and long .. need to find a way to abstract and reuse it in a simpler way

### Switching Scenes
1- Create a new scene file 
2- Add the new scene to the configs, which in my current template can found in `src/game.ts` config object
```Javascript
  scene: [PreloadScene, MainScene, Level_1, PreloadLevel_1],
```
3- Switch scene. The way I'm doing it is adding it to an onClick event listener. The code in the function is as follows: 
```javascript
this.scene.start('Level_1')
```



## Interesting encounters 
Shaders are video game stuff that is basically code that tells the graphics of the game to either play cool effects or control light and darkness. 
One of the shader languages is GLSL (OpenGL Shading Language) most probably works with WebGL as well. Looking forward to play around with it



## More Resources
- Notes for Phaser 3 [Page](https://rexrainbow.github.io/phaser3-rex-notes/docs/site/). It's somewhat better to navigate the Phaser 3 APIs here.
- [Phaser-utitlity](https://npm.io/package/phaser-utility) has some awesome utility classes to speed up some repetitive tasks.