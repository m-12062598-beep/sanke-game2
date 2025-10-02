<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>简易3D我的世界</title>
    <style>
        body { margin:0; overflow:hidden; }
        #info { position:fixed;top:10px;left:10px;color:#fff;z-index:10;background:rgba(0,0,0,0.4);padding:8px 16px;border-radius:8px;}
        #tip { position:fixed;bottom:10px;left:10px;color:#fff;z-index:10;background:rgba(0,0,0,0.4);padding:6px 12px;border-radius:8px;}
    </style>
</head>
<body>
<div id="info">WASD/方向键移动，鼠标旋转，左键放方块，右键挖方块</div>
<div id="tip">点击画面激活操作</div>
<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/examples/js/controls/PointerLockControls.js"></script>
<script>
const WORLD_SIZE = 16, BLOCK_SIZE = 2;
let scene = new THREE.Scene();
scene.background = new THREE.Color(0xaeefff);
let camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
let renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// 地面
let groundGeo = new THREE.BoxGeometry(WORLD_SIZE*BLOCK_SIZE, BLOCK_SIZE, WORLD_SIZE*BLOCK_SIZE);
let groundMat = new THREE.MeshLambertMaterial({color:0x55aa55});
let ground = new THREE.Mesh(groundGeo, groundMat);
ground.position.set(WORLD_SIZE, -BLOCK_SIZE/2, WORLD_SIZE);
scene.add(ground);

// 光源
let light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(10,20,10);
scene.add(light);
scene.add(new THREE.AmbientLight(0xffffff, 0.5));

// 方块组
let blocks = new THREE.Group();
scene.add(blocks);

// 初始生成一些方块
for(let x=2;x<WORLD_SIZE-2;x++)
for(let z=2;z<WORLD_SIZE-2;z++)
    if(Math.random()<0.15){
        let h = 1+Math.floor(Math.random()*3);
        for(let y=0;y<h;y++){
            let cube = createBlock(x,y+1,z);
            blocks.add(cube);
        }
    }

function createBlock(x,y,z){
    let mat = new THREE.MeshLambertMaterial({color:0xdeb887});
    let mesh = new THREE.Mesh(new THREE.BoxGeometry(BLOCK_SIZE,BLOCK_SIZE,BLOCK_SIZE), mat);
    mesh.position.set(x*BLOCK_SIZE, y*BLOCK_SIZE, z*BLOCK_SIZE);
    mesh.userData = {x,y,z};
    return mesh;
}

// 控制器
let controls = new THREE.PointerLockControls(camera, renderer.domElement);
camera.position.set(BLOCK_SIZE*2, BLOCK_SIZE*2, BLOCK_SIZE*2);
document.body.addEventListener('click', ()=>controls.lock());
controls.addEventListener('lock', ()=>{document.getElementById('tip').style.display='none';});
controls.addEventListener('unlock', ()=>{document.getElementById('tip').style.display='block';});

// 移动
let move = {forward:false,back:false,left:false,right:false};
let velocity = new THREE.Vector3();
let speed = 0.12;
document.addEventListener('keydown',e=>{
    if(e.code==='KeyW'||e.code==='ArrowUp') move.forward=true;
    if(e.code==='KeyS'||e.code==='ArrowDown') move.back=true;
    if(e.code==='KeyA'||e.code==='ArrowLeft') move.left=true;
    if(e.code==='KeyD'||e.code==='ArrowRight') move.right=true;
});
document.addEventListener('keyup',e=>{
    if(e.code==='KeyW'||e.code==='ArrowUp') move.forward=false;
    if(e.code==='KeyS'||e.code==='ArrowDown') move.back=false;
    if(e.code==='KeyA'||e.code==='ArrowLeft') move.left=false;
    if(e.code==='KeyD'||e.code==='ArrowRight') move.right=false;
});

// 鼠标点击放置/删除方块
renderer.domElement.addEventListener('mousedown',function(e){
    if(!controls.isLocked) return;
    let mouse = new THREE.Vector2(0,0);
    let raycaster = new THREE.Raycaster();
    raycaster.setFromCamera(mouse, camera);
    let intersects = raycaster.intersectObjects(blocks.children);
    if(intersects.length>0){
        let obj = intersects[0].object;
        let pos = obj.position.clone();
        let normal = intersects[0].face.normal;
        if(e.button===0){
            // 左键放方块
            let newPos = pos.clone().add(normal.clone().multiplyScalar(BLOCK_SIZE));
            let exists = blocks.children.some(b=>b.position.distanceTo(newPos)<1);
            if(!exists && newPos.y>=BLOCK_SIZE){
                let cube = createBlock(
                    Math.round(newPos.x/BLOCK_SIZE),
                    Math.round(newPos.y/BLOCK_SIZE),
                    Math.round(newPos.z/BLOCK_SIZE)
                );
                blocks.add(cube);
            }
        }else if(e.button===2){
            // 右键挖方块
            if(pos.y>BLOCK_SIZE){ // 不允许挖地面
                blocks.remove(obj);
            }
        }
    }
});
// 禁止右键菜单
renderer.domElement.addEventListener('contextmenu',e=>e.preventDefault());

// 动画循环
function animate(){
    requestAnimationFrame(animate);
    if(controls.isLocked){
        velocity.set(0,0,0);
        if(move.forward) velocity.z -= speed;
        if(move.back) velocity.z += speed;
        if(move.left) velocity.x -= speed;
        if(move.right) velocity.x += speed;
        controls.moveRight(velocity.x);
        controls.moveForward(velocity.z);
    }
    renderer.render(scene, camera);
}
animate();

// 自适应窗口
window.addEventListener('resize',()=>{
    camera.aspect = window.innerWidth/window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
});
</script>
</body>
</html>
