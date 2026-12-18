
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Love Ibrahim</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #000;
}

canvas {
  width: 100%;
  height: 100%;
  display: block;
}

h1 {
  position: absolute;
  top: 12%;
  width: 100%;
  text-align: center;
  color: #f9c7d8;
  font: clamp(22px,5vw,32px) Georgia,serif;
  letter-spacing: 4px;
  text-shadow: 0 0 10px #ff477e, 0 0 28px #b50045;
}
</style>
</head>

<body>

<h1>MY LOVE IBRAHIM</h1>
<canvas id="heart"></canvas>

<script>
const canvas = document.getElementById("heart");
const ctx = canvas.getContext("2d");

const words = [
"أحبك","I LOVE YOU","TE AMO","JE T'AIME",
"TI AMO","愛してる","사랑해","我爱你",
"ICH LIEBE DICH","EU TE AMO","TE QUIERO",
"SENI SEVIYORUM","VOLIM TE","KOCHAM CIĘ",
"Я ТЕБЯ ЛЮБЛЮ","Σ'ΑΓΑΠΩ","Mahal kita",
"Люблю тебя","Te iubesc","Szeretlek",
"Ik hou van jou","ฉันรักคุณ","אני אוהב אותך"
];

let W, H, D, S;
let items = [];

const colors = [
"#ffd9e5",
"#ffb0c7",
"#ff8eae",
"#f5c1d2"
];

function inside(x,y) {
  const a = x*x + y*y - 1;
  return a*a*a - x*x*y*y*y <= 0;
}

function resize() {
  W = innerWidth;
  H = innerHeight;
  D = Math.min(devicePixelRatio || 1, 2);

  canvas.width = W * D;
  canvas.height = H * D;

  ctx.setTransform(D,0,0,D,0,0);

  S = Math.min(W*.39,H*.29);
  buildHeart();
}

function buildHeart() {
  items = [];

  const font = Math.max(7,Math.min(10,S*.026));
  const rowGap = font*1.25;
  const spacing = font*.22;

  ctx.font = `bold ${font}px Georgia`;

  let index = 0;

  for(let py=-S*1.02; py<=S*.92; py+=rowGap) {

    const y = -py/S;
    const margin = font*.75/S;

    let left = null;
    let intervals = [];

    for(let x=-1.3; x<=1.3; x+=.0012) {
      const safe =
        inside(x,y+margin) &&
        inside(x,y-margin);

      if(safe && left===null) left=x;

      if(!safe && left!==null) {
        intervals.push([left,x]);
        left=null;
      }
    }

    if(left!==null) intervals.push([left,1.3]);

    for(const [a,b] of intervals) {

      const L = a*S+font*.65;
      const R = b*S-font*.65;
      const available = R-L;

      if(available<font*2.5) continue;

      let chosen = [];
      let total = 0;
      let attempts = 0;

      while(attempts<words.length*2) {

        const word = words[index%words.length];
        const width = ctx.measureText(word).width;
        const extra = chosen.length ? spacing : 0;

        if(total+width+extra>available) break;

        chosen.push({word,width});
        total += width+extra;

        index++;
        attempts++;
      }

      if(!chosen.length) {
        let best=null;

        for(let j=0;j<words.length;j++) {
          const candidate=words[(index+j)%words.length];
          const width=ctx.measureText(candidate).width;

          if(width<=available && (!best || width>best.width)) {
            best={word:candidate,width};
          }
        }

        if(!best) continue;

        chosen=[best];
        total=best.width;
        index++;
      }

      let cursor=(L+R-total)/2;

      for(const item of chosen) {

        items.push({
          word:item.word,
          x:cursor+item.width/2,
          y:py,
          font,
          color:colors[items.length%4]
        });

        cursor+=item.width+spacing;
      }
    }
  }
}

// Smooth 3D heart animation
function draw(time) {

  const elapsed = time/1000;

  ctx.clearRect(0,0,W,H);

  // Gentle heartbeat
  const pulse =
    1 + Math.sin(elapsed*2.1)*.009
      + Math.sin(elapsed*4.2)*.002;

  // Smooth continuous rotation
  const angle = elapsed*.24;

  const ca = Math.cos(angle);
  const sa = Math.sin(angle);

  const tilt = .20 + Math.sin(elapsed*.45)*.06;

  const ct = Math.cos(tilt);
  const st = Math.sin(tilt);

  const depth = S*.22;
  const layers = 9;

  ctx.save();

  ctx.translate(W/2,H*.55);
  ctx.scale(pulse,pulse);

  // 3D depth layers
  for(let layer=layers;layer>=0;layer--) {

    const z=(layer/layers-.5)*depth;
    const shade=layer/layers;

    ctx.save();

    for(const p of items) {

      const x=p.x;
      const y=p.y;

      const rx=x*ca-z*sa;
      const rz=x*sa+z*ca;

      const ry=y*ct-rz*st;
      const finalZ=y*st+rz*ct;

      const perspective=1/(1+finalZ/(S*5));

      if(perspective<.75) continue;

      const px=rx*perspective;
      const py=ry*perspective;

      ctx.font=`bold ${p.font*perspective}px Georgia`;
      ctx.textAlign="center";
      ctx.textBaseline="middle";

      if(layer===0) {

        ctx.fillStyle=p.color;
        ctx.shadowColor="#ff3978";
        ctx.shadowBlur=6;

      } else {

        ctx.fillStyle=
          `rgb(${Math.round(155+shade*75)},
          ${Math.round(35+shade*65)},
          ${Math.round(65+shade*85)})`;

        ctx.shadowColor="#750d38";
        ctx.shadowBlur=1;
      }

      ctx.fillText(p.word,px,py);
    }

    ctx.restore();
  }

  ctx.restore();

  requestAnimationFrame(draw);
}

addEventListener("resize",resize);

resize();

requestAnimationFrame(draw);

</script>
</body>
</html>
