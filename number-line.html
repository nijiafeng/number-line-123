<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>交互式数轴 · 跳转数值 · 完整显示</title>
    <style>
        :root {
            --bg: #f9fafb;
            --card-bg: #ffffff;
            --text: #1f2937;
            --text-secondary: #6b7280;
            --border: #e5e7eb;
            --shadow-lg: 0 4px 16px rgba(0, 0, 0, 0.08);
            --coral: #f87171;
            --blue: #60a5fa;
            --radius: 12px;
            --radius-sm: 8px;
        }
        * { margin:0; padding:0; box-sizing:border-box; }
        body {
            font-family: 'Inter', 'PingFang SC', 'Microsoft YaHei', sans-serif;
            background: linear-gradient(135deg, #f0f4f8, #e8edf3, #f5f3f0, #f0f4f8);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        .main-container {
            background: #fff;
            border-radius: 20px;
            box-shadow: 0 4px 16px rgba(0,0,0,0.08);
            padding: 24px 24px 18px;
            max-width: 1060px;
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 14px;
            position: relative;
            overflow: hidden;
        }
        .main-container::before {
            content: '';
            position: absolute;
            top: 0; left: 0; right: 0; height: 4px;
            background: linear-gradient(90deg, #f87171, #fbbf24, #60a5fa, #a78bfa, #f87171);
            border-radius: 20px 20px 0 0;
            opacity: 0.7;
        }
        .header { display:flex; align-items:center; gap:10px; padding-top:4px; }
        .header h1 { font-size:1.25rem; font-weight:700; color:#1f2937; }
        .header .badge { font-size:0.7rem; font-weight:600; background:#eef2ff; color:#6366f1; padding:3px 10px; border-radius:20px; }
        .canvas-wrapper {
            width:100%; display:flex; justify-content:center; background:#fafbfc;
            border-radius:12px; border:1px solid #e5e7eb; padding:6px;
        }
        canvas { display:block; max-width:100%; height:auto; cursor:crosshair; border-radius:6px; touch-action:none; }
        .controls {
            display:flex; flex-wrap:wrap; align-items:center; gap:12px; justify-content:center;
        }
        .control-group {
            display:flex; align-items:center; gap:7px; background:#f9fafb;
            padding:9px 14px; border-radius:8px; border:1px solid #e5e7eb;
        }
        .control-group label { font-size:0.84rem; font-weight:600; color:#6b7280; }
        .control-group input {
            width:74px; padding:6px 8px; border:1px solid #d1d5db;
            border-radius:6px; font-size:0.88rem; font-weight:500; text-align:center; font-family:inherit;
        }
        .control-group button {
            padding:6px 12px; border:none; border-radius:6px; background:#6366f1; color:#fff;
            font-size:0.82rem; font-weight:600; cursor:pointer; transition:0.2s;
        }
        .control-group button:hover { background:#4f46e5; }
        .info-pill {
            display:flex; align-items:center; gap:6px; background:#fefce8;
            border:1px solid #fde68a; padding:8px 14px; border-radius:20px;
            font-size:0.82rem; font-weight:600; color:#92400e;
        }
        .info-pill .dot { width:7px; height:7px; border-radius:50%; background:#f59e0b; animation:pulse 1.8s infinite; }
        @keyframes pulse { 0%,100%{opacity:0.4;transform:scale(1);} 50%{opacity:1;transform:scale(1.6);} }
        .legend-row { display:flex; gap:18px; font-size:0.78rem; color:#6b7280; font-weight:500; }
        .legend-swatch { width:26px; height:13px; border-radius:4px; }
        .legend-swatch.coral { background:#f87171; opacity:0.85; }
        .legend-swatch.blue { background:#60a5fa; opacity:0.85; }
    </style>
</head>
<body>
<div class="main-container">
    <div class="header">
        <h1>交互式数轴</h1>
        <span class="badge">跳转数值</span>
    </div>
    <div class="legend-row">
        <span><span class="legend-swatch coral"></span> 距左大格线距离</span>
        <span><span class="legend-swatch blue"></span> 距右大格线距离</span>
    </div>
    <div class="canvas-wrapper" id="canvasWrapper">
        <canvas id="numberAxis"></canvas>
    </div>
    <div class="controls">
        <div class="control-group">
            <label for="leftValue">左端点值</label>
            <input type="number" id="leftValue" value="0" step="any">
        </div>
        <div class="control-group">
            <label for="smallPerLarge">每大格小格数</label>
            <input type="number" id="smallPerLarge" value="10" min="1" max="50" step="1">
        </div>
        <div class="info-pill">
            <span class="dot"></span> 每小格 = <strong id="perTickValue">1</strong>
        </div>
        <div class="control-group">
            <label for="rightValue">右端点值</label>
            <input type="number" id="rightValue" value="30" step="any">
        </div>
        <!-- 跳转控件，无任何装饰图标 -->
        <div class="control-group">
            <label for="jumpValue">跳转到数值</label>
            <input type="number" id="jumpValue" value="15" step="any" placeholder="输入数值">
            <button id="jumpBtn">跳转</button>
        </div>
    </div>
</div>
<script>
    (function() {
        const canvas = document.getElementById('numberAxis');
        const ctx = canvas.getContext('2d');
        const leftInput = document.getElementById('leftValue');
        const rightInput = document.getElementById('rightValue');
        const smallPerLargeInput = document.getElementById('smallPerLarge');
        const perTickValueEl = document.getElementById('perTickValue');
        const jumpInput = document.getElementById('jumpValue');
        const jumpBtn = document.getElementById('jumpBtn');

        const LARGE_COUNT = 3, LARGE_LINES = 4;
        const W = 1000, H = 420;
        const AXIS_W = 900;
        const START_X = (W - AXIS_W) / 2;
        const END_X = START_X + AXIS_W;
        const AXIS_Y = 150;
        const LARGE_H = 58, SMALL_H = 28;

        let leftVal = 0, rightVal = 30, range = 30;
        let smallPerLarge = 10, totalSmall = 30;
        let smallSpacing = AXIS_W / totalSmall;
        let largeSpacing = smallSpacing * smallPerLarge;
        let perSmall = 1, perLarge = 10;
        let largeX = [];

        let mouseX = null, mouseY = null;
        let nearAxis = false, onCanvas = false;
        let jumpLocked = false;
        let jumpTimeout = null;

        function updateLargeX() {
            largeX = [];
            for (let i = 0; i < LARGE_LINES; i++) largeX.push(START_X + i * largeSpacing);
        }

        function updateValues() {
            let l = parseFloat(leftInput.value) || 0;
            let r = parseFloat(rightInput.value) || 30;
            let s = parseInt(smallPerLargeInput.value) || 10;
            if (s < 1) s = 1;
            if (s > 50) s = 50;
            if (r < l) [l, r] = [r, l];
            else if (r === l) r = l + 1;
            leftInput.value = l;
            rightInput.value = r;
            smallPerLargeInput.value = s;
            leftVal = l; rightVal = r; smallPerLarge = s;
            range = rightVal - leftVal;
            totalSmall = LARGE_COUNT * smallPerLarge;
            smallSpacing = AXIS_W / totalSmall;
            largeSpacing = smallSpacing * smallPerLarge;
            perSmall = range / totalSmall;
            perLarge = range / LARGE_COUNT;
            updateLargeX();
            perTickValueEl.textContent = formatNum(perSmall);
        }

        function formatNum(num, maxDec = 4) {
            if (Number.isInteger(num)) return num.toString();
            const rounded = parseFloat(num.toFixed(maxDec));
            if (Math.abs(rounded - Math.round(rounded)) < 1e-10) return Math.round(rounded).toString();
            return rounded.toFixed(maxDec).replace(/\.?0+$/, '');
        }

        function getCoords(e) {
            const rect = canvas.getBoundingClientRect();
            return {
                x: (e.clientX - rect.left) * (W / rect.width),
                y: (e.clientY - rect.top) * (H / rect.height)
            };
        }

        function valueAt(cx) {
            const clamped = Math.max(START_X, Math.min(END_X, cx));
            return leftVal + (clamped - START_X) / AXIS_W * range;
        }

        function xFromValue(value) {
            const ratio = (value - leftVal) / range;
            return START_X + ratio * AXIS_W;
        }

        function findInterval(val) {
            const vals = [];
            for (let i = 0; i < LARGE_LINES; i++) vals.push(leftVal + i * perLarge);
            let li = 0, ri = LARGE_LINES - 1;
            for (let i = 0; i < LARGE_LINES - 1; i++) {
                if (val >= vals[i] && val <= vals[i+1]) { li = i; ri = i+1; break; }
            }
            if (val < vals[0]) { li = 0; ri = 0; }
            if (val > vals[LARGE_LINES-1]) { li = LARGE_LINES-1; ri = LARGE_LINES-1; }
            return { lv: vals[li], rv: vals[ri], lx: largeX[li], rx: largeX[ri] };
        }

        function roundRect(x, y, w, h, r) {
            const rad = Math.min(r, w/2, h/2);
            ctx.beginPath();
            ctx.moveTo(x+rad, y);
            ctx.lineTo(x+w-rad, y);
            ctx.arcTo(x+w, y, x+w, y+rad, rad);
            ctx.lineTo(x+w, y+h-rad);
            ctx.arcTo(x+w, y+h, x+w-rad, y+h, rad);
            ctx.lineTo(x+rad, y+h);
            ctx.arcTo(x, y+h, x, y+h-rad, rad);
            ctx.lineTo(x, y+rad);
            ctx.arcTo(x, y, x+rad, y, rad);
            ctx.closePath();
        }

        function drawDistanceText(text, x, y, width, color) {
            ctx.fillStyle = color;
            if (width < 18) {
                ctx.font = '600 10px "Inter","PingFang SC"';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'bottom';
                ctx.fillText(text, x, y - 4);
            } else if (width < 40) {
                ctx.font = '600 11px "Inter","PingFang SC"';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(text, x, y);
            } else {
                ctx.font = '700 12px "Inter","PingFang SC"';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(text, x, y);
            }
        }

        function draw() {
            ctx.clearRect(0, 0, W, H);
            ctx.fillStyle = '#fdfdfe'; ctx.fillRect(0, 0, W, H);

            const extra = 25;
            ctx.strokeStyle = '#374151'; ctx.lineWidth = 2.5;
            ctx.beginPath(); ctx.moveTo(START_X - extra, AXIS_Y); ctx.lineTo(END_X + extra, AXIS_Y); ctx.stroke();
            ctx.fillStyle = '#374151';
            ctx.beginPath(); ctx.moveTo(END_X+extra+8, AXIS_Y); ctx.lineTo(END_X+extra-6, AXIS_Y-7); ctx.lineTo(END_X+extra-6, AXIS_Y+7); ctx.fill();
            ctx.beginPath(); ctx.arc(START_X-extra, AXIS_Y, 4.5, 0, Math.PI*2); ctx.fill();

            for (let i = 0; i <= totalSmall; i++) {
                const x = START_X + i * smallSpacing;
                if (largeX.some(lx => Math.abs(lx-x)<0.5)) continue;
                ctx.strokeStyle = '#9ca3af'; ctx.lineWidth = 1.2;
                ctx.beginPath(); ctx.moveTo(x, AXIS_Y); ctx.lineTo(x, AXIS_Y - SMALL_H); ctx.stroke();
            }
            for (let i = 0; i < LARGE_LINES; i++) {
                const x = largeX[i];
                ctx.strokeStyle = '#1f2937'; ctx.lineWidth = 3;
                ctx.beginPath(); ctx.moveTo(x, AXIS_Y); ctx.lineTo(x, AXIS_Y - LARGE_H); ctx.stroke();
                ctx.fillStyle = '#1f2937'; ctx.beginPath(); ctx.arc(x, AXIS_Y - LARGE_H - 3, 3, 0, Math.PI*2); ctx.fill();
            }
            ctx.fillStyle = '#374151'; ctx.font = '600 13px "Inter","PingFang SC"'; ctx.textAlign = 'center'; ctx.textBaseline = 'top';
            for (let i = 0; i < LARGE_LINES; i++) {
                ctx.fillText(formatNum(leftVal + i * perLarge), largeX[i], AXIS_Y + 16);
            }

            if (nearAxis && mouseX !== null && onCanvas) {
                const cx = mouseX;
                const val = valueAt(cx);
                const inv = findInterval(val);

                ctx.strokeStyle = 'rgba(99,102,241,0.3)'; ctx.lineWidth = 1; ctx.setLineDash([3,6]);
                ctx.beginPath(); ctx.moveTo(cx, AXIS_Y); ctx.lineTo(cx, AXIS_Y - LARGE_H - 8); ctx.stroke(); ctx.setLineDash([]);
                ctx.fillStyle = 'rgba(99,102,241,0.7)'; ctx.beginPath(); ctx.arc(cx, AXIS_Y, 5, 0, Math.PI*2); ctx.fill();
                ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(cx, AXIS_Y, 2.5, 0, Math.PI*2); ctx.fill();

                if (inv.lx !== inv.rx) {
                    ctx.fillStyle = 'rgba(248,113,113,0.18)'; ctx.fillRect(inv.lx-4, AXIS_Y-LARGE_H-2, 8, LARGE_H+4);
                    ctx.strokeStyle = 'rgba(239,68,68,0.5)'; ctx.lineWidth = 2;
                    ctx.beginPath(); ctx.moveTo(inv.lx, AXIS_Y); ctx.lineTo(inv.lx, AXIS_Y-LARGE_H); ctx.stroke();
                    ctx.fillStyle = 'rgba(96,165,250,0.18)'; ctx.fillRect(inv.rx-4, AXIS_Y-LARGE_H-2, 8, LARGE_H+4);
                    ctx.strokeStyle = 'rgba(59,130,246,0.5)';
                    ctx.beginPath(); ctx.moveTo(inv.rx, AXIS_Y); ctx.lineTo(inv.rx, AXIS_Y-LARGE_H); ctx.stroke();

                    const barY = AXIS_Y + 34, barH = 40;
                    const totalW = inv.rx - inv.lx;
                    const distL = val - inv.lv, distR = inv.rv - val;
                    const leftW = Math.max(0, Math.min(totalW, (distL / (inv.rv - inv.lv)) * totalW));
                    const rightW = totalW - leftW;

                    ctx.fillStyle = '#f3f4f6'; roundRect(inv.lx-1, barY-1, totalW+2, barH+2, 10); ctx.fill();
                    ctx.strokeStyle = '#d1d5db'; ctx.lineWidth = 1; ctx.stroke();

                    const leftText = Math.round(distL).toString();
                    const leftCenterX = inv.lx + leftW / 2;
                    if (leftW > 0.5) {
                        ctx.fillStyle = '#fca5a5'; roundRect(inv.lx, barY, leftW, barH, 9); ctx.fill();
                        ctx.strokeStyle = '#ef4444'; ctx.stroke();
                        drawDistanceText(leftText, leftCenterX, barY + barH/2, leftW, '#7f1d1d');
                    } else {
                        drawDistanceText(leftText, inv.lx, barY, 0, '#7f1d1d');
                    }

                    const rightText = Math.round(distR).toString();
                    const rightStartX = inv.rx - rightW;
                    const rightCenterX = rightStartX + rightW / 2;
                    if (rightW > 0.5) {
                        ctx.fillStyle = '#93c5fd'; roundRect(rightStartX, barY, rightW, barH, 9); ctx.fill();
                        ctx.strokeStyle = '#3b82f6'; ctx.stroke();
                        drawDistanceText(rightText, rightCenterX, barY + barH/2, rightW, '#1e3a5f');
                    } else {
                        drawDistanceText(rightText, inv.rx, barY, 0, '#1e3a5f');
                    }

                    ctx.fillStyle = '#6b7280'; ctx.font = '500 10px "Inter"'; ctx.textAlign = 'center'; ctx.textBaseline = 'bottom';
                    ctx.fillText('距左', inv.lx + totalW*0.25, barY - 4);
                    ctx.fillText('距右', inv.lx + totalW*0.75, barY - 4);
                }

                const ax = Math.max(START_X, Math.min(END_X, cx));
                ctx.strokeStyle = '#4b5563'; ctx.lineWidth = 2; ctx.setLineDash([4,3]);
                ctx.beginPath(); ctx.moveTo(ax, AXIS_Y-52); ctx.lineTo(ax, AXIS_Y-4); ctx.stroke(); ctx.setLineDash([]);
                ctx.fillStyle = '#ef4444'; ctx.beginPath(); ctx.moveTo(ax, AXIS_Y); ctx.lineTo(ax-9, AXIS_Y-16); ctx.lineTo(ax+9, AXIS_Y-16); ctx.fill();
                ctx.strokeStyle = '#dc2626'; ctx.lineWidth = 1.5; ctx.stroke();
                const intText = Math.round(val).toString();
                ctx.font = '700 14px "Inter"'; const tw = ctx.measureText(intText).width;
                const bw = Math.max(tw+22, 58), bh = 30, bx = ax - bw/2, by = AXIS_Y-82;
                ctx.fillStyle = '#fef2f2'; roundRect(bx, by, bw, bh, 8); ctx.fill();
                ctx.strokeStyle = '#f87171'; ctx.stroke();
                ctx.fillStyle = '#991b1b'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
                ctx.fillText(intText, ax, by + bh/2);
            }

            if (!nearAxis || !onCanvas) {
                ctx.fillStyle = '#cbd5e1'; ctx.font = '500 13px "Inter"'; ctx.textAlign = 'center';
                ctx.fillText('👆 将鼠标移到数轴附近或使用跳转功能', W/2, AXIS_Y-75);
            }
        }

        function render() { draw(); }

        function jumpToValue(value) {
            const num = parseFloat(value);
            if (isNaN(num)) return;
            let targetX = xFromValue(num);
            targetX = Math.max(START_X, Math.min(END_X, targetX));
            mouseX = targetX;
            mouseY = AXIS_Y;
            nearAxis = true;
            onCanvas = true;
            if (jumpTimeout) clearTimeout(jumpTimeout);
            jumpLocked = true;
            jumpTimeout = setTimeout(() => { jumpLocked = false; }, 100);
            render();
            const actualValue = valueAt(targetX);
            jumpInput.value = Math.round(actualValue);
        }

        canvas.addEventListener('mousemove', e => {
            if (jumpLocked) return;
            const c = getCoords(e); mouseX = c.x; mouseY = c.y; onCanvas = true;
            nearAxis = Math.abs(c.y - AXIS_Y) < 90 && c.x >= START_X-20 && c.x <= END_X+20;
            render();
        });
        canvas.addEventListener('mouseleave', () => { onCanvas = false; nearAxis = false; render(); });
        canvas.addEventListener('touchmove', e => {
            e.preventDefault();
            if (jumpLocked) return;
            const t = e.touches[0], c = getCoords(t);
            mouseX = c.x; mouseY = c.y; onCanvas = true;
            nearAxis = Math.abs(c.y - AXIS_Y) < 90 && c.x >= START_X-20 && c.x <= END_X+20;
            render();
        }, { passive: false });
        canvas.addEventListener('touchstart', e => { e.preventDefault(); e.target.dispatchEvent(new TouchEvent('touchmove', { touches: e.touches })); });
        canvas.addEventListener('touchend', () => { onCanvas = false; nearAxis = false; render(); });

        leftInput.addEventListener('input', () => { updateValues(); render(); });
        rightInput.addEventListener('input', () => { updateValues(); render(); });
        smallPerLargeInput.addEventListener('input', () => { updateValues(); render(); });

        jumpBtn.addEventListener('click', () => jumpToValue(jumpInput.value));
        jumpInput.addEventListener('keypress', e => {
            if (e.key === 'Enter') jumpToValue(jumpInput.value);
        });

        window.addEventListener('resize', () => {
            canvas.style.width = Math.min(canvas.parentElement.clientWidth - 12, 1000) + 'px';
        });

        canvas.width = W; canvas.height = H;
        updateValues();
        canvas.style.width = Math.min(canvas.parentElement.clientWidth - 12, 1000) + 'px';
        render();

        document.addEventListener('keydown', e => {
            if (e.key === 'r' && !e.ctrlKey && document.activeElement === document.body) {
                leftInput.value = '0'; rightInput.value = '30'; smallPerLargeInput.value = '10';
                updateValues(); render();
            }
        });
    })();
</script>
</body>
</html>
