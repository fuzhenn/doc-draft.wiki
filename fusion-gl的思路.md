# 创建一个新的类GLCanvas
```js
const canvas = document.getElementById('canvas');
const glCanvas = new GLCanvas(canvas);

renderer = new THREE.WebGLRenderer({
    canvas: glCanvas
});
```

```js
class GLCanvas {
  constructor(canvas) {
    this.gl = canvas.getContext('webgl');
  }

  createContext(name) {
     const id = generateId();
     //返回虚拟的Context, GLContent对象
     return new GLContext(this.gl);
  }
}
```

# GLContext中记录当前的webgl数据和context

真实Context有的方法, GLContext中也具有, 分为两类方法
* 方法和program无关的, 直接调用真实Context的相应方法
  * createBuffer/createTexture
* 方法和program有关, 则在调用前useProgram后再调用真实Context上的方法
  * bindBuffer/drawElements/uniform*


```js
class GLContext {
   constructor(gl) {
     this.gl = gl;
   }    
   // 与program无关
   createBuffer() {
     return this.gl.createBuffer();
   }
   
   //激活program, 并记录
   useProgram(program) {     
     this.program = program;
     this.gl.useProgram(program);
     this.gl.program = program;
   }
   
   bindBuffer(target, buffer) {
      if (this.gl.program !== this.program) {
        this.useProgram(this.program);
      }
      return this.gl.bindBuffer(target, buffer);
   }

   drawElements(mode, count, type, offset) {
      if (this.gl.program !== this.program) {
        this.useProgram(this.program);
      }
      return this.gl.drawElements.apply(this.gl, arguments);
   }
}
```