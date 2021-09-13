HTML5에서 도입된 웹에서의 이미지 랜더링 기술 webgl로 3d도 가능하다.

# OffscreenCanvas
화면에 그리지 않는 캔버스로 다른 곳에 사용하기 위한 이미지를 그린다.  
웹워커에서 랜더링을 수행하여 메인쓰레드의 작업에 이미지 처리가 영향을 받지 않게 할 수 있다.

```
//웹 워커로 캔버스 제어를 넘겨주는 코드
var htmlCanvas = document.getElementById("canvas");
var offscreen = htmlCanvas.transferControlToOffscreen();//transferControlToOffscreen매소드를 이용해서 해당 캔버스의 제어를 offscreen으로 넘겨준다.

var worker = new Worker("offscreencanvas.js");
worker.postMessage({canvas: offscreen}, [offscreen]);//두 번째 인자로 전해진 값은 메인 쓰레드에서 더 이상 사용 할 수 없다. 권한이 워커로 넘어간다.
//워커는 dom에 접근 하지 못하기 때문에 이런 방식으로 워커로 제어를 넘겨주면 해당 캔버스를 조작 할 수 있다.
//오프스크린 자체를 워커로 넘겨주는것을 불가능하다.
//worker.js
...
const workercode = () => {
    onmessage = async function (e) {
        const canvas = e.data.canvas;
        const imageInfos = e.data.imageInfos;
        const ctx = canvas.getContext("2d");
        const imgblob = await fetch(imageInfos[0].thumbnailUrl)//워커에서 이미지를 비동기적으로 가져오려면 fetch를 사용한다.
            .then((r) => r.blob());//blob으로 이미지를 변환 하고,
        const img = await this.createImageBitmap(imgblob);//blob으로 이미지비트맵을 만들어서
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);//이 이미지를 캔버스에 그릴 수 있다.
//위와 같은 방식으로 비동기적으로 캔버스에 이미지를 그릴 수 있다.
//워커에서 그리면 canvas에 반영되고,
//반영된 canvas는 다른 canvas에서 제한없이 접근 가능하다.
    }
};
...
```
