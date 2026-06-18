# 🎨 Customization Guide

Want to make Mail Destroyer your own? Here's how to customize everything!

## Color Scheme

### Change the Gradient Background

In `mail-destroyer.html`, find this line:
```css
background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
```

Try these color combinations:

**Dark Purple:**
```css
background: linear-gradient(135deg, #2d1b69 0%, #1a0f3d 100%);
```

**Deep Space:**
```css
background: linear-gradient(135deg, #0f0c29 0%, #302b63 100%);
```

**Ocean:**
```css
background: linear-gradient(135deg, #0c3c26 0%, #1a5c3a 100%);
```

**Sunset:**
```css
background: linear-gradient(135deg, #5a2d0c 0%, #8b4513 100%);
```

### Change the Title Gradient

Find the `h1` styling:
```css
background: linear-gradient(45deg, #ff6b6b, #ff9ff3, #54a0ff);
```

Try these:

**Fire:**
```css
background: linear-gradient(45deg, #ff4500, #ff6b00, #ff8c00);
```

**Neon:**
```css
background: linear-gradient(45deg, #00ff88, #00ffff, #ff00ff);
```

**Electric:**
```css
background: linear-gradient(45deg, #ffff00, #ff6600, #ff0000);
```

---

## Weapon Balance

### Adjust Damage Values

Find the `handleAttack()` function and modify these damage values:

```javascript
case 'flamethrower':
    damage = 4;  // Change this number (higher = more damage)
    break;
case 'rocks':
    damage = 6;  // Change this number
    break;
case 'scorpions':
    damage = 5;  // Change this number
    break;
case 'hurricane':
    damage = 7;  // Change this number
    break;
```

**Tip:** Keep flamethrower low (rapid-fire), rocks/scorpions medium, and hurricane high (powerful but slow).

### Adjust Particle Counts

More particles = more visual effect but potentially slower performance.

In the attack functions:

```javascript
// In createFlameAttack()
for (let i = 0; i < 15; i++) {  // Change 15 to more or fewer particles
```

Recommended ranges:
- Flamethrower: 10-20
- Rocks: 6-10
- Scorpions: 4-8
- Hurricane: 15-30

---

## Physics Tweaks

### Email Physics

In the `update()` function:

```javascript
email.vy += 0.15;      // Gravity (higher = falls faster)
email.vx *= 0.96;      // Friction X (lower = more slide)
email.vy *= 0.96;      // Friction Y (lower = more bounce)
```

### Knockback Power

In `handleAttack()`:
```javascript
const knockback = damage / 10;  // Increase numerator for more knockback
email.vx += (dx / dist) * knockback;
email.vy += (dy / dist) * knockback;
```

---

## Sound Effects

### Adjust Sound Volumes

In the `SoundManager` class, find each `case` statement. Look for:

```javascript
gain.gain.setValueAtTime(0.15 * intensity, now);  // Change 0.15
```

Numbers typically range from 0 (silent) to 0.3 (loud). Adjust to taste:

- 0.05 = quiet whisper
- 0.15 = medium (default)
- 0.3 = loud

### Change Sound Types

Each weapon uses a different oscillator type:

```javascript
osc.type = 'sine';      // Try: 'sine', 'square', 'triangle', 'sawtooth'
```

Experiment:
- `sine` = smooth, pure tone
- `square` = harsh, digital
- `triangle` = soft buzz
- `sawtooth` = harsh buzz

---

## Visual Effects

### Change Flame Color

Find in the `render()` function:
```javascript
ctx.fillStyle = `hsl(${Math.random() * 30}, 100%, ${Math.random() * 40 + 40}%)`;
```

HSL breakdown:
- First value (0-360) = hue. 0-30 = red/orange (fire). Try 0-60 for reds/yellows, 200-240 for blues
- Second value (0-100) = saturation. 100 = full color
- Third value (0-100) = lightness. 0-50 = darker

**Blue Fire:**
```javascript
ctx.fillStyle = `hsl(${200 + Math.random() * 60}, 100%, ${Math.random() * 40 + 40}%)`;
```

**Green Acid:**
```javascript
ctx.fillStyle = `hsl(${100 + Math.random() * 40}, 100%, ${Math.random() * 40 + 40}%)`;
```

### Change Crack Color

Find this line:
```javascript
ctx.strokeStyle = 'rgba(255, 107, 107, 0.6)';  // Red cracks
```

Try these:
- `rgba(100, 200, 255, 0.6)` = Blue
- `rgba(150, 100, 255, 0.6)` = Purple
- `rgba(100, 255, 150, 0.6)` = Green

---

## Text Changes

### Change the Title

In `index.html`:
```html
<h1>⚡ MAIL DESTROYER ⚡</h1>
```

Try:
```html
<h1>💣 REJECTION ANNIHILATOR 💣</h1>
<h1>🔥 FLAME THE PAIN 🔥</h1>
<h1>💥 STRESS BREAKER 💥</h1>
```

### Change Tagline

In `index.html`:
```html
<p class="tagline">
    Transform Your Job Search Frustrations Into Satisfying Destruction
</p>
```

### Change Game Instructions

In `mail-destroyer.html`, find:
```javascript
ctx.fillText('📧 Upload a rejection email to destroy it!', canvas.width / 2, canvas.height / 2);
```

---

## Advanced: Add New Weapons

### Create a New Weapon

1. Add a button in `mail-destroyer.html`:
```html
<button class="weapon-btn" data-weapon="laser" onclick="selectWeapon('laser')">
    <span class="weapon-emoji">🔫</span>
    Laser
</button>
```

2. Add attack function:
```javascript
function createLaserAttack(x, y) {
    for (let i = 0; i < 12; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = 5 + Math.random() * 7;
        gameState.particles.push({
            x: x,
            y: y,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed,
            life: 1,
            type: 'laser',
            size: 2 + Math.random() * 3
        });
    }
}
```

3. Add case in `handleAttack()`:
```javascript
case 'laser':
    damage = 8;
    createLaserAttack(x, y);
    soundManager.playSound('laser', 0.8);
    break;
```

4. Add sound in SoundManager:
```javascript
case 'laser':
    osc.frequency.setValueAtTime(600, now);
    osc.frequency.exponentialRampToValueAtTime(100, now + 0.1);
    osc.type = 'sine';
    gain.gain.setValueAtTime(0.2 * intensity, now);
    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.1);
    osc.stop(now + 0.1);
    break;
```

5. Add rendering in `render()`:
```javascript
} else if (p.type === 'laser') {
    ctx.strokeStyle = '#ffff00';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(p.x - p.vx, p.y - p.vy);
    ctx.lineTo(p.x, p.y);
    ctx.stroke();
}
```

---

## Performance Optimization

### If the game is running slow:

1. **Reduce particle counts** - Lower the numbers in attack functions
2. **Disable cracks** - Comment out the `createCrack()` call
3. **Simplify sounds** - Use simpler oscillator types
4. **Reduce canvas size** - Limit the game-container max-width

---

## Mobile Optimization

Add to `<head>` for better mobile experience:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

Adjust touch events (add to canvas event listeners):
```javascript
canvas.addEventListener('touchstart', (e) => {
    const touch = e.touches[0];
    const rect = canvas.getBoundingClientRect();
    const x = touch.clientX - rect.left;
    const y = touch.clientY - rect.top;
    handleAttack(x, y);
});
```

---

## Need More Help?

- Check the comments in the code
- Experiment! Game development is learning by doing
- Share your customizations on GitHub!

**Have fun customizing!** 🎨✨
