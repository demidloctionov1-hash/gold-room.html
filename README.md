<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GOLD ROOM — Casino</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', 'Segoe UI', system-ui, sans-serif; user-select: none; }

:root {
    --bg-0: #0a0e1a;
    --bg-1: #111827;
    --bg-2: #1a2234;
    --bg-3: #243049;
    --line: #2a3550;
    --text: #e8ecf4;
    --dim: #7a8599;
    --gold: #f5c542;
    --gold-2: #e0a82e;
    --green: #16c784;
    --red: #ea3943;
    --blue: #3b82f6;
    --purple: #a855f7;
}

html, body { height: 100%; }
body {
    background: var(--bg-0);
    color: var(--text);
    overflow-x: hidden;
    background-image: 
        radial-gradient(circle at 20% 0%, rgba(245,197,66,0.06) 0%, transparent 50%),
        radial-gradient(circle at 80% 100%, rgba(59,130,246,0.05) 0%, transparent 50%);
}

.top-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 28px;
    background: rgba(17,24,39,0.85);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--line);
    position: sticky;
    top: 0;
    z-index: 50;
}
.logo { display: flex; align-items: center; gap: 10px; font-weight: 800; font-size: 20px; letter-spacing: 1px; }
.logo-mark {
    width: 34px; height: 34px;
    background: linear-gradient(135deg, #f5c542, #b8860b);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-weight: 900; color: #1a1a1a;
    box-shadow: 0 0 20px rgba(245,197,66,0.4);
    font-size: 18px;
}
.logo-text { background: linear-gradient(90deg, #f5c542, #fff3b0); -webkit-background-clip: text; background-clip: text; color: transparent; }

.user-block { display: flex; gap: 10px; align-items: center; }
.balance {
    display: flex; align-items: center;
    background: var(--bg-2); border: 1px solid var(--line);
    border-radius: 8px; padding: 8px 4px 8px 14px;
    gap: 8px; font-weight: 600;
}
.balance-amount { color: var(--gold); font-variant-numeric: tabular-nums; }
.btn-deposit {
    background: linear-gradient(135deg, var(--green), #0ea572);
    color: white; border: none; padding: 8px 16px;
    border-radius: 6px; font-weight: 700; cursor: pointer;
    font-size: 13px; letter-spacing: 0.3px;
}
.btn-deposit:hover { filter: brightness(1.1); }
.avatar {
    width: 36px; height: 36px; border-radius: 50%;
    background: linear-gradient(135deg, #3b82f6, #a855f7);
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; cursor: pointer;
}

.layout {
    display: grid;
    grid-template-columns: 1fr 300px;
    gap: 20px;
    padding: 20px 28px;
    max-width: 1500px;
    margin: 0 auto;
}
@media (max-width: 1000px) {
    .layout { grid-template-columns: 1fr; }
    .sidebar { display: none; }
}

.main-col { min-width: 0; }

.game-tabs {
    display: flex; gap: 8px;
    background: var(--bg-1); padding: 8px;
    border-radius: 12px; border: 1px solid var(--line);
    margin-bottom: 20px; overflow-x: auto;
}
.tab {
    flex: 1; min-width: 110px;
    background: transparent; border: none; color: var(--dim);
    padding: 12px 16px; border-radius: 8px; cursor: pointer;
    font-weight: 600; font-size: 14px;
    display: flex; align-items: center; justify-content: center;
    gap: 8px; transition: all 0.2s; white-space: nowrap;
}
.tab:hover { color: var(--text); background: var(--bg-2); }
.tab.active {
    background: linear-gradient(135deg, var(--bg-3), var(--bg-2));
    color: var(--gold);
    box-shadow: inset 0 0 0 1px var(--gold);
}
.tab-icon { font-size: 18px; }

.game-view { display: none; }
.game-view.active { display: block; animation: fadeIn 0.3s; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }

.game-panel {
    background: var(--bg-1);
    border: 1px solid var(--line);
    border-radius: 16px;
    overflow: hidden;
    display: grid;
    grid-template-columns: 320px 1fr;
}
@media (max-width: 850px) {
    .game-panel { grid-template-columns: 1fr; }
}

.game-sidebar { padding: 24px; background: var(--bg-2); border-right: 1px solid var(--line); }
.game-stage {
    padding: 32px;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    min-height: 500px; position: relative;
}

.field-label {
    font-size: 11px; color: var(--dim);
    text-transform: uppercase; letter-spacing: 1px;
    margin-bottom: 6px; font-weight: 600;
}
.field {
    background: var(--bg-0); border: 1px solid var(--line);
    border-radius: 8px; padding: 10px 12px;
    color: var(--text); font-size: 15px; width: 100%;
    font-weight: 600; font-family: inherit;
    margin-bottom: 14px; outline: none;
    transition: border-color 0.15s;
}
.field:focus { border-color: var(--gold); }

.bet-presets {
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 6px; margin-bottom: 14px;
}
.preset {
    background: var(--bg-0); border: 1px solid var(--line);
    color: var(--dim); padding: 8px; border-radius: 6px;
    cursor: pointer; font-size: 12px; font-weight: 600;
    transition: 0.15s;
}
.preset:hover { color: var(--text); border-color: var(--gold); }

.btn-primary {
    width: 100%;
    background: linear-gradient(135deg, var(--gold), var(--gold-2));
    color: #1a1a1a; border: none; padding: 14px;
    border-radius: 8px; font-weight: 800; font-size: 15px;
    cursor: pointer; letter-spacing: 0.5px;
    text-transform: uppercase; transition: 0.2s;
    box-shadow: 0 4px 14px rgba(245,197,66,0.25);
}
.btn-primary:hover { transform: translateY(-1px); box-shadow: 0 6px 18px rgba(245,197,66,0.35); }
.btn-primary:disabled { background: var(--bg-3); color: var(--dim); cursor: not-allowed; box-shadow: none; transform: none; }

.btn-green { background: linear-gradient(135deg, var(--green), #0ea572); color: white; }
.btn-red { background: linear-gradient(135deg, var(--red), #b91c1c); color: white; }

.info-row {
    display: flex; justify-content: space-between;
    padding: 10px 0; border-bottom: 1px solid var(--line);
    font-size: 13px;
}
.info-row:last-child { border-bottom: none; }
.info-row .k { color: var(--dim); }
.info-row .v { font-weight: 700; font-variant-numeric: tabular-nums; }
.info-row .v.gold { color: var(--gold); }
.info-row .v.green { color: var(--green); }

/* ========= MINES ========= */
.mines-board {
    display: grid; grid-template-columns: repeat(5, 1fr);
    gap: 8px; width: 100%; max-width: 420px;
}
.mine-tile {
    aspect-ratio: 1;
    background: linear-gradient(135deg, var(--bg-3), var(--bg-2));
    border: 1px solid var(--line); border-radius: 10px;
    cursor: pointer; position: relative;
    transition: transform 0.15s, border-color 0.15s;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
}
.mine-tile::before {
    content: ''; position: absolute; inset: 0;
    background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.08), transparent 60%);
}
.mine-tile:hover:not(.revealed) {
    transform: translateY(-2px); border-color: var(--gold);
    box-shadow: 0 4px 12px rgba(245,197,66,0.2);
}
.mine-tile.revealed { cursor: default; animation: reveal 0.4s; }
@keyframes reveal {
    0% { transform: scale(0.8) rotateY(0); }
    50% { transform: scale(1.05) rotateY(90deg); }
    100% { transform: scale(1) rotateY(0); }
}
.mine-tile.gem {
    background: linear-gradient(135deg, #0ea572, #16c784);
    border-color: #16c784;
    box-shadow: 0 0 20px rgba(22,199,132,0.4);
}
.mine-tile.bomb {
    background: linear-gradient(135deg, #b91c1c, #ea3943);
    border-color: #ea3943;
    box-shadow: 0 0 20px rgba(234,57,67,0.5);
    animation: bombExplode 0.5s;
}
@keyframes bombExplode {
    0%, 100% { transform: scale(1); }
    25% { transform: scale(1.15) rotate(-3deg); }
    50% { transform: scale(0.95) rotate(3deg); }
    75% { transform: scale(1.05); }
}
.mine-tile svg { width: 55%; height: 55%; position: relative; z-index: 1; }

/* ========= DICE ========= */
.dice-stage { width: 100%; max-width: 500px; text-align: center; }
.dice-result-box { margin-bottom: 40px; }
.dice-number {
    font-size: 120px; font-weight: 900;
    font-variant-numeric: tabular-nums;
    background: linear-gradient(135deg, var(--gold), #fff3b0);
    -webkit-background-clip: text; background-clip: text;
    color: transparent; line-height: 1;
    transition: transform 0.3s;
}
.dice-number.rolling { animation: diceRoll 0.6s; }
@keyframes diceRoll {
    0%, 100% { transform: scale(1); }
    25% { transform: scale(1.2) rotate(-5deg); }
    50% { transform: scale(0.9) rotate(5deg); }
    75% { transform: scale(1.1); }
}
.dice-number.win { background: linear-gradient(135deg, var(--green), #0ea572); -webkit-background-clip: text; background-clip: text; }
.dice-number.lose { background: linear-gradient(135deg, var(--red), #b91c1c); -webkit-background-clip: text; background-clip: text; }

.dice-choices {
    display: grid; grid-template-columns: repeat(5, 1fr);
    gap: 12px; margin-bottom: 30px;
}
.dice-choice {
    aspect-ratio: 1;
    background: linear-gradient(135deg, var(--bg-3), var(--bg-2));
    border: 2px solid var(--line); border-radius: 12px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 36px; font-weight: 900; color: var(--text);
    transition: all 0.2s; position: relative; overflow: hidden;
}
.dice-choice::before {
    content: ''; position: absolute; inset: 0;
    background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.1), transparent 60%);
}
.dice-choice:hover {
    transform: translateY(-4px); border-color: var(--gold);
    box-shadow: 0 6px 20px rgba(245,197,66,0.3);
}
.dice-choice.selected {
    background: linear-gradient(135deg, var(--gold), var(--gold-2));
    color: #1a1a1a; border-color: var(--gold);
    box-shadow: 0 0 30px rgba(245,197,66,0.5);
}

.dice-info-box {
    background: var(--bg-2); border: 1px solid var(--line);
    border-radius: 10px; padding: 20px; margin-top: 20px;
}

/* ========= ROULETTE ========= */
.roulette-stage {
    width: 100%;
    max-width: 900px;
}

.roulette-wheel-wrap {
    display: flex;
    justify-content: center;
    align-items: center;
    margin-bottom: 24px;
    position: relative;
}

.roulette-wheel-container {
    position: relative;
    width: 340px;
    height: 340px;
}

.roulette-wheel {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    position: relative;
    box-shadow: 
        0 0 0 8px #1a1a1a,
        0 0 0 12px var(--gold),
        0 0 0 16px #1a1a1a,
        0 0 40px rgba(245,197,66,0.4),
        inset 0 0 30px rgba(0,0,0,0.5);
}

.roulette-wheel.spinning {
    transition: transform 6s cubic-bezier(0.17, 0.67, 0.21, 0.99);
}

.wheel-pointer {
    position: absolute;
    top: -18px;
    left: 50%;
    transform: translateX(-50%);
    width: 0;
    height: 0;
    border-left: 14px solid transparent;
    border-right: 14px solid transparent;
    border-top: 22px solid var(--gold);
    z-index: 10;
    filter: drop-shadow(0 0 8px rgba(245,197,66,0.8));
}

.wheel-center {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 70px;
    height: 70px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, #3a3a3a, #0a0a0a);
    border: 3px solid var(--gold);
    z-index: 5;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 900;
    font-size: 20px;
    color: var(--gold);
    box-shadow: 0 0 20px rgba(0,0,0,0.8), inset 0 0 10px rgba(245,197,66,0.3);
}

/* ШАРИК */
.wheel-ball-orbit {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 6;
    pointer-events: none;
    transition: transform 6s cubic-bezier(0.17, 0.67, 0.21, 0.99);
}
.wheel-ball-orbit.spinning {
    /* transition задаётся динамически */
}
.wheel-ball {
    position: absolute;
    top: 8px;
    left: 50%;
    transform: translateX(-50%);
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, #ffffff, #c0c0c0 60%, #808080);
    box-shadow: 
        0 0 8px rgba(255,255,255,0.8),
        0 0 15px rgba(245,197,66,0.4),
        inset 0 -2px 3px rgba(0,0,0,0.3);
}
.wheel-ball::after {
    content: '';
    position: absolute;
    top: 3px;
    left: 4px;
    width: 5px;
    height: 5px;
    border-radius: 50%;
    background: rgba(255,255,255,0.9);
    filter: blur(1px);
}

.roulette-result {
    text-align: center;
    margin-bottom: 20px;
    padding: 14px;
    background: var(--bg-2);
    border: 1px solid var(--line);
    border-radius: 10px;
}
.result-number {
    display: inline-block;
    min-width: 60px;
    padding: 8px 16px;
    border-radius: 8px;
    font-size: 32px;
    font-weight: 900;
    margin: 0 8px;
    vertical-align: middle;
}
.result-number.red { background: linear-gradient(135deg, #b91c1c, #ea3943); color: white; }
.result-number.black { background: linear-gradient(135deg, #1f2937, #374151); color: white; }
.result-number.green { background: linear-gradient(135deg, #047857, #16c784); color: white; }

/* БЕТ-СТОЛ */
.bet-table {
    background: linear-gradient(135deg, #0a3d1f, #0d4a26);
    border: 3px solid var(--gold);
    border-radius: 12px;
    padding: 12px;
    box-shadow: inset 0 0 30px rgba(0,0,0,0.5), 0 0 20px rgba(245,197,66,0.2);
}

.bet-grid {
    display: grid;
    grid-template-columns: 50px repeat(12, 1fr);
    gap: 3px;
}

.bet-cell {
    position: relative;
    height: 48px;
    border: 1px solid rgba(245,197,66,0.4);
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 800;
    font-size: 15px;
    color: white;
    cursor: pointer;
    transition: all 0.15s;
    background: transparent;
    overflow: hidden;
}
.bet-cell:hover {
    transform: scale(1.05);
    z-index: 5;
    box-shadow: 0 0 15px rgba(245,197,66,0.6);
    border-color: var(--gold);
}
.bet-cell.red-cell { background: linear-gradient(135deg, #b91c1c, #dc2626); }
.bet-cell.black-cell { background: linear-gradient(135deg, #1f2937, #374151); }
.bet-cell.green-cell { background: linear-gradient(135deg, #047857, #059669); }
.bet-cell.outside-cell { 
    background: rgba(0,0,0,0.3); 
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.bet-cell .chip {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 28px;
    height: 28px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, var(--gold), var(--gold-2));
    border: 2px dashed #1a1a1a;
    color: #1a1a1a;
    font-size: 9px;
    font-weight: 900;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 2px 6px rgba(0,0,0,0.5);
    z-index: 2;
    animation: chipDrop 0.3s;
}
@keyframes chipDrop {
    0% { transform: translate(-50%, -200%) scale(0.5); opacity: 0; }
    60% { transform: translate(-50%, -40%) scale(1.1); }
    100% { transform: translate(-50%, -50%) scale(1); opacity: 1; }
}

.bet-cell.winning {
    animation: winFlash 0.6s ease-in-out 3;
}
@keyframes winFlash {
    0%, 100% { box-shadow: 0 0 15px rgba(245,197,66,0.6); }
    50% { box-shadow: 0 0 40px rgba(245,197,66,1), 0 0 60px rgba(22,199,132,0.8); }
}

.bet-cell .payout {
    position: absolute;
    bottom: 2px;
    right: 3px;
    font-size: 8px;
    color: rgba(255,255,255,0.6);
    font-weight: 600;
}

.bets-panel {
    background: var(--bg-0);
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 12px;
    margin-top: 12px;
    max-height: 180px;
    overflow-y: auto;
}
.bets-panel h4 {
    font-size: 11px;
    color: var(--dim);
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 8px;
}
.bet-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 6px 8px;
    background: var(--bg-2);
    border-radius: 6px;
    margin-bottom: 4px;
    font-size: 12px;
    animation: slideIn 0.3s;
}
.bet-item .bet-name { color: var(--text); font-weight: 600; }
.bet-item .bet-amount { color: var(--gold); font-weight: 800; }

.total-bet-bar {
    display: flex;
    justify-content: space-between;
    padding: 10px 12px;
    background: linear-gradient(135deg, rgba(245,197,66,0.1), rgba(245,197,66,0.05));
    border: 1px solid var(--gold);
    border-radius: 8px;
    margin-top: 8px;
    font-weight: 800;
}

/* ========= SCRATCH CARDS ========= */
.cards-stage { width: 100%; max-width: 700px; }

.cards-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
    margin-bottom: 24px;
    padding: 20px;
    background: var(--bg-2);
    border-radius: 16px;
    border: 1px solid var(--line);
}

.scratch-card {
    aspect-ratio: 3/4;
    perspective: 1000px;
    cursor: pointer;
    position: relative;
    transition: opacity 0.3s, filter 0.3s;
}
.scratch-card.disabled {
    cursor: not-allowed;
    opacity: 0.35;
    filter: grayscale(0.7) brightness(0.6);
    pointer-events: none;
}
.scratch-inner {
    position: relative;
    width: 100%;
    height: 100%;
    transition: transform 0.7s cubic-bezier(0.4, 0.2, 0.2, 1);
    transform-style: preserve-3d;
}
.scratch-card.flipped .scratch-inner { transform: rotateY(180deg); }

.scratch-card.fake-flip .scratch-inner {
    animation: fakeFlipSequence 2.4s ease-in-out forwards;
}
@keyframes fakeFlipSequence {
    0%   { transform: rotateY(0); }
    20%  { transform: rotateY(180deg); }
    55%  { transform: rotateY(180deg); }
    75%  { transform: rotateY(360deg); }
    100% { transform: rotateY(540deg); }
}

.scratch-face, .scratch-back {
    position: absolute; inset: 0;
    border-radius: 12px;
    backface-visibility: hidden;
    display: flex;
    align-items: center; justify-content: center;
    flex-direction: column;
    overflow: hidden;
}
.scratch-back {
    background: repeating-linear-gradient(45deg, #2a3550 0, #2a3550 8px, #1f2937 8px, #1f2937 16px);
    border: 2px solid var(--gold);
    box-shadow: inset 0 0 0 3px var(--bg-1), 0 0 15px rgba(245,197,66,0.2);
}
.scratch-back::before {
    content: 'GR';
    font-size: 28px; font-weight: 900;
    color: var(--gold); letter-spacing: 2px;
    text-shadow: 0 0 10px rgba(245,197,66,0.5);
}
.scratch-back::after {
    content: ''; position: absolute; inset: 6px;
    border: 1px dashed rgba(245,197,66,0.4);
    border-radius: 8px;
}
.scratch-card:hover:not(.flipped):not(.fake-flip):not(.disabled):not(.transforming) .scratch-back {
    border-color: #fff3b0;
    box-shadow: inset 0 0 0 3px var(--bg-1), 0 0 25px rgba(245,197,66,0.5);
}

.scratch-face {
    background: linear-gradient(135deg, var(--bg-2), var(--bg-3));
    border: 2px solid var(--line);
    transform: rotateY(180deg);
    padding: 8px;
    transition: border-color 0.3s, box-shadow 0.3s, background 0.4s;
}
.scratch-face img {
    width: 60%; height: 60%;
    object-fit: contain;
    filter: drop-shadow(0 4px 8px rgba(0,0,0,0.5));
    transition: transform 0.3s, filter 0.3s;
}
.scratch-face .prize-label {
    font-size: 10px; color: var(--dim);
    text-transform: uppercase; letter-spacing: 1px;
    margin-top: 4px; font-weight: 700;
    transition: color 0.3s;
}
.scratch-face .prize-multi {
    font-size: 14px; font-weight: 900;
    color: var(--gold); margin-top: 2px;
    transition: color 0.3s;
}

.scratch-card.fake-reveal { animation: fakeShake 0.6s; }
.scratch-card.fake-reveal .scratch-face {
    border-color: var(--red) !important;
    box-shadow: 0 0 30px rgba(234,57,67,0.6) !important;
    background: linear-gradient(135deg, #2a1414, #3a1a1a);
}
.scratch-card.fake-reveal .scratch-face img {
    filter: drop-shadow(0 4px 8px rgba(0,0,0,0.5)) saturate(0.5) brightness(0.7);
}
.scratch-card.fake-reveal .scratch-face .prize-label { color: var(--red); }
.scratch-card.fake-reveal .scratch-face .prize-multi { color: var(--red); }
@keyframes fakeShake {
    0%, 100% { transform: translateX(0); }
    20% { transform: translateX(-8px) rotate(-2deg); }
    40% { transform: translateX(8px) rotate(2deg); }
    60% { transform: translateX(-5px) rotate(-1deg); }
    80% { transform: translateX(5px) rotate(1deg); }
}

.scratch-card.transforming .scratch-face { animation: magicTransform 1.2s ease-in-out; }
@keyframes magicTransform {
    0% { border-color: var(--red); box-shadow: 0 0 30px rgba(234,57,67,0.6); background: linear-gradient(135deg, #2a1414, #3a1a1a); transform: rotateY(180deg) scale(1); }
    20% { transform: rotateY(180deg) scale(0.9); filter: blur(2px) brightness(2); }
    40% { border-color: var(--gold); box-shadow: 0 0 60px rgba(245,197,66,0.9); background: linear-gradient(135deg, #3a2a10, #4a3520); transform: rotateY(180deg) scale(1.15); filter: blur(0) brightness(1.5); }
    60% { transform: rotateY(180deg) scale(1.1); filter: brightness(1.3); }
    80% { transform: rotateY(180deg) scale(1.05); }
    100% { border-color: var(--gold); box-shadow: 0 0 60px rgba(245,197,66,1), 0 0 100px rgba(245,197,66,0.5); background: linear-gradient(135deg, var(--bg-2), var(--bg-3)); transform: rotateY(180deg) scale(1); filter: brightness(1); }
}

.scratch-card.transforming .scratch-face img { animation: imgTransform 1.2s ease-in-out; }
@keyframes imgTransform {
    0% { transform: scale(1) rotate(0); filter: drop-shadow(0 4px 8px rgba(0,0,0,0.5)) saturate(0.5) brightness(0.7); }
    30% { transform: scale(0.5) rotate(-180deg); filter: blur(8px) brightness(3); opacity: 0.3; }
    50% { transform: scale(0.2) rotate(-360deg); filter: blur(12px) brightness(5); opacity: 0; }
    70% { transform: scale(0.5) rotate(-540deg); filter: blur(8px) brightness(3); opacity: 0.5; }
    100% { transform: scale(1) rotate(-720deg); filter: drop-shadow(0 4px 8px rgba(0,0,0,0.5)) saturate(1) brightness(1); opacity: 1; }
}

.scratch-card.matched .scratch-face {
    border-color: var(--gold);
    box-shadow: 0 0 30px rgba(245,197,66,0.6);
    animation: matchPulse 1.2s infinite;
}
.scratch-card.matched .scratch-face img { animation: matchBounce 0.6s; }
@keyframes matchPulse {
    0%, 100% { box-shadow: 0 0 30px rgba(245,197,66,0.6); }
    50% { box-shadow: 0 0 50px rgba(245,197,66,1); }
}
@keyframes matchBounce {
    0% { transform: scale(1); }
    30% { transform: scale(1.3) rotate(-10deg); }
    60% { transform: scale(0.9) rotate(5deg); }
    100% { transform: scale(1) rotate(0); }
}

.scratch-card.grand-win .scratch-face {
    border-color: var(--gold);
    box-shadow: 0 0 60px rgba(245,197,66,1), 0 0 100px rgba(245,197,66,0.5);
    animation: grandGlow 1s infinite;
}
@keyframes grandGlow {
    0%, 100% { box-shadow: 0 0 60px rgba(245,197,66,1), 0 0 100px rgba(245,197,66,0.5); }
    50% { box-shadow: 0 0 80px rgba(245,197,66,1), 0 0 150px rgba(245,197,66,0.8); }
}

.match-bar {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 20px;
    padding: 14px;
    background: var(--bg-2);
    border-radius: 10px;
    border: 1px solid var(--line);
    align-items: center;
}
.match-bar-label {
    font-size: 11px;
    color: var(--dim);
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: 700;
    margin-right: 8px;
}
.match-dot {
    width: 44px; height: 44px;
    border-radius: 50%;
    background: var(--bg-0);
    border: 2px solid var(--line);
    display: flex; align-items: center; justify-content: center;
    font-weight: 900;
    font-size: 18px;
    color: var(--dim);
    transition: all 0.3s;
    position: relative;
}
.match-dot.filled {
    background: linear-gradient(135deg, var(--gold), var(--gold-2));
    border-color: var(--gold);
    color: #1a1a1a;
    box-shadow: 0 0 18px rgba(245,197,66,0.6);
    animation: dotPop 0.5s;
}
.match-dot.filled::after {
    content: '';
    position: absolute;
    inset: -6px;
    border-radius: 50%;
    border: 2px solid var(--gold);
    opacity: 0.4;
    animation: ringPulse 1.5s infinite;
}
@keyframes ringPulse {
    0%, 100% { transform: scale(1); opacity: 0.4; }
    50% { transform: scale(1.15); opacity: 0; }
}
@keyframes dotPop {
    0% { transform: scale(0.3) rotate(-180deg); }
    60% { transform: scale(1.25) rotate(10deg); }
    100% { transform: scale(1) rotate(0); }
}

.legend {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    padding: 16px;
    background: var(--bg-2);
    border-radius: 10px;
    border: 1px solid var(--line);
}
.legend-item {
    display: flex; align-items: center;
    gap: 10px; padding: 6px;
    border-radius: 6px;
}
.legend-item img { width: 36px; height: 36px; object-fit: contain; }
.legend-item .n { font-size: 12px; color: var(--dim); }
.legend-item .m { font-size: 13px; font-weight: 800; color: var(--gold); }

/* ========= CRASH ========= */
.crash-stage { width: 100%; max-width: 700px; position: relative; }
.crash-display {
    position: relative;
    height: 340px;
    background: linear-gradient(180deg, var(--bg-2), var(--bg-1));
    border: 1px solid var(--line);
    border-radius: 16px;
    overflow: hidden;
    margin-bottom: 16px;
}
.crash-canvas { width: 100%; height: 100%; display: block; }
.crash-multi {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 84px;
    font-weight: 900;
    font-variant-numeric: tabular-nums;
    background: linear-gradient(135deg, var(--gold), #fff3b0);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    pointer-events: none;
    z-index: 2;
    text-align: center;
    line-height: 1;
    width: 100%;
}
.crash-multi.idle { font-size: 28px; background: linear-gradient(135deg, var(--dim), var(--text)); -webkit-background-clip: text; background-clip: text; }
.crash-multi.countdown { font-size: 120px; animation: countPulse 1s ease-in-out infinite; }
@keyframes countPulse {
    0%, 100% { transform: translate(-50%, -50%) scale(1); }
    50% { transform: translate(-50%, -50%) scale(1.1); }
}
.crash-multi.flying { background: linear-gradient(135deg, var(--green), #0ea572); -webkit-background-clip: text; background-clip: text; }
.crash-multi.crashed { background: linear-gradient(135deg, var(--red), #b91c1c); -webkit-background-clip: text; background-clip: text; animation: crashShake 0.5s; }
@keyframes crashShake {
    0%, 100% { transform: translate(-50%, -50%); }
    20% { transform: translate(-52%, -48%); }
    40% { transform: translate(-48%, -52%); }
    60% { transform: translate(-52%, -52%); }
    80% { transform: translate(-48%, -48%); }
}
.crash-status {
    position: absolute;
    top: 16px;
    left: 16px;
    padding: 6px 12px;
    background: rgba(0,0,0,0.6);
    border: 1px solid var(--line);
    border-radius: 6px;
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1px;
    z-index: 2;
    backdrop-filter: blur(4px);
}
.crash-status.idle { color: var(--dim); }
.crash-status.countdown { color: var(--gold); }
.crash-status.flying { color: var(--green); }
.crash-status.crashed { color: var(--red); }

.crash-history {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    padding: 12px;
    background: var(--bg-2);
    border-radius: 10px;
    border: 1px solid var(--line);
    min-height: 50px;
}
.crash-hist-item {
    padding: 6px 10px;
    border-radius: 6px;
    font-weight: 800;
    font-size: 12px;
    font-variant-numeric: tabular-nums;
}
.crash-hist-item.low { background: rgba(234,57,67,0.15); color: var(--red); border: 1px solid rgba(234,57,67,0.3); }
.crash-hist-item.mid { background: rgba(245,197,66,0.15); color: var(--gold); border: 1px solid rgba(245,197,66,0.3); }
.crash-hist-item.high { background: rgba(22,199,132,0.15); color: var(--green); border: 1px solid rgba(22,199,132,0.3); }

/* Confetti */
.confetti-container { position: fixed; inset: 0; pointer-events: none; z-index: 999; overflow: hidden; }
.confetti {
    position: absolute;
    width: 10px; height: 10px;
    top: -20px;
    animation: confettiFall linear forwards;
}
@keyframes confettiFall {
    to { transform: translateY(110vh) rotate(720deg); opacity: 0; }
}

/* Sidebar */
.sidebar { display: flex; flex-direction: column; gap: 16px; }
.side-card {
    background: var(--bg-1);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 16px;
}
.side-card h3 {
    font-size: 12px; color: var(--dim);
    text-transform: uppercase; letter-spacing: 1px;
    margin-bottom: 12px; font-weight: 700;
    display: flex; align-items: center; gap: 8px;
}
.live-dot {
    width: 8px; height: 8px;
    background: var(--red);
    border-radius: 50%;
    animation: pulse 1.5s infinite;
}
@keyframes pulse {
    0%, 100% { opacity: 1; box-shadow: 0 0 0 0 rgba(234,57,67,0.7); }
    50% { opacity: 0.6; box-shadow: 0 0 0 6px rgba(234,57,67,0); }
}
.live-feed { display: flex; flex-direction: column; gap: 8px; max-height: 300px; overflow-y: auto; }
.live-item {
    display: flex; align-items: center; gap: 10px;
    padding: 8px; background: var(--bg-2);
    border-radius: 6px; font-size: 12px;
    animation: slideIn 0.4s;
}
@keyframes slideIn { from { opacity: 0; transform: translateX(-10px); } to { opacity: 1; transform: none; } }
.live-avatar {
    width: 28px; height: 28px; border-radius: 50%;
    background: linear-gradient(135deg, #3b82f6, #a855f7);
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; font-size: 11px; flex-shrink: 0;
}
.live-info { flex: 1; min-width: 0; }
.live-name { font-weight: 600; color: var(--text); }
.live-game { color: var(--dim); font-size: 11px; }
.live-win { font-weight: 800; color: var(--green); font-variant-numeric: tabular-nums; }

.promo {
    background: linear-gradient(135deg, #1a2234, #243049);
    border: 1px solid var(--gold);
    border-radius: 12px; padding: 20px;
    position: relative; overflow: hidden;
}
.promo::before {
    content: ''; position: absolute;
    top: -50%; right: -50%;
    width: 200%; height: 200%;
    background: radial-gradient(circle, rgba(245,197,66,0.15), transparent 40%);
}
.promo-tag {
    display: inline-block;
    background: var(--gold); color: #1a1a1a;
    padding: 3px 10px; border-radius: 4px;
    font-size: 10px; font-weight: 800;
    letter-spacing: 1px; margin-bottom: 10px;
    position: relative;
}
.promo h4 {
    font-size: 18px; margin-bottom: 6px;
    position: relative;
    background: linear-gradient(90deg, #f5c542, #fff3b0);
    -webkit-background-clip: text; background-clip: text;
    color: transparent;
}
.promo p { font-size: 12px; color: var(--dim); position: relative; line-height: 1.5; }

.modal-bg {
    display: none; position: fixed; inset: 0;
    background: rgba(0,0,0,0.75);
    backdrop-filter: blur(4px);
    z-index: 100;
    align-items: center; justify-content: center;
}
.modal-bg.active { display: flex; }
.modal-box {
    background: var(--bg-1);
    border: 1px solid var(--line);
    border-radius: 16px; padding: 28px;
    width: 90%; max-width: 420px;
    animation: modalIn 0.3s;
}
@keyframes modalIn { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: none; } }
.modal-box h2 {
    font-size: 20px; margin-bottom: 6px;
    background: linear-gradient(90deg, #f5c542, #fff3b0);
    -webkit-background-clip: text; background-clip: text;
    color: transparent;
}
.modal-box .sub { color: var(--dim); font-size: 13px; margin-bottom: 20px; }
.pay-methods { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 16px; }
.pay-method {
    background: var(--bg-2); border: 1px solid var(--line);
    padding: 14px; border-radius: 8px; cursor: pointer;
    font-weight: 600; font-size: 13px; color: var(--text);
    transition: 0.15s; display: flex; align-items: center; gap: 10px;
}
.pay-method:hover { border-color: var(--gold); }
.pay-method.active { border-color: var(--gold); background: rgba(245,197,66,0.08); }
.pay-icon {
    width: 28px; height: 28px; border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    font-weight: 900; font-size: 12px; color: white;
}
.amount-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 16px; }
.amt-btn {
    background: var(--bg-2); border: 1px solid var(--line);
    color: var(--text); padding: 12px; border-radius: 6px;
    cursor: pointer; font-weight: 700; font-size: 14px;
    transition: 0.15s;
}
.amt-btn:hover { border-color: var(--gold); color: var(--gold); }
.modal-actions { display: flex; gap: 10px; }
.modal-actions button { flex: 1; }
.btn-ghost {
    background: transparent; border: 1px solid var(--line);
    color: var(--dim); padding: 12px; border-radius: 8px;
    cursor: pointer; font-weight: 600;
}
.btn-ghost:hover { color: var(--text); border-color: var(--text); }

.toast {
    position: fixed; bottom: 30px; right: 30px;
    background: var(--bg-2); border: 1px solid var(--line);
    border-radius: 10px; padding: 14px 20px;
    display: flex; align-items: center; gap: 12px;
    z-index: 200; transform: translateX(120%);
    transition: transform 0.3s;
    box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    max-width: 320px;
}
.toast.show { transform: none; }
.toast.win { border-color: var(--green); }
.toast.lose { border-color: var(--red); }
.toast-icon {
    width: 32px; height: 32px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-weight: 900; flex-shrink: 0;
}
.toast.win .toast-icon { background: var(--green); color: white; }
.toast.lose .toast-icon { background: var(--red); color: white; }
.toast-text { font-size: 13px; font-weight: 600; }

::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: var(--bg-0); }
::-webkit-scrollbar-thumb { background: var(--bg-3); border-radius: 3px; }
::-webkit-scrollbar-thumb:hover { background: var(--gold); }
</style>
</head>
<body>

<div class="top-bar">
    <div class="logo">
        <div class="logo-mark">G</div>
        <div class="logo-text">GOLD ROOM</div>
    </div>
    <div class="user-block">
        <div class="balance">
            <span style="color:var(--dim);font-size:12px;">Баланс</span>
            <span class="balance-amount" id="balance">100 000.00</span>
            <span style="color:var(--dim);font-size:12px;">₽</span>
        </div>
        <button class="btn-deposit" onclick="openModal()">+ Пополнить</button>
        <div class="avatar">U</div>
    </div>
</div>

<div class="layout">
    <div class="main-col">
        <div class="game-tabs">
            <button class="tab active" onclick="switchGame('mines', this)"><span class="tab-icon">💣</span> Mines</button>
            <button class="tab" onclick="switchGame('dice', this)"><span class="tab-icon">🎲</span> Dice</button>
            <button class="tab" onclick="switchGame('roulette', this)"><span class="tab-icon">🎰</span> Roulette</button>
            <button class="tab" onclick="switchGame('cards', this)"><span class="tab-icon">🎴</span> Scratch</button>
            <button class="tab" onclick="switchGame('crash', this)"><span class="tab-icon">🚀</span> Crash</button>
        </div>

        <!-- MINES -->
        <div class="game-view active" id="view-mines">
            <div class="game-panel">
                <div class="game-sidebar">
                    <div class="field-label">Сумма ставки</div>
                    <input type="number" class="field" id="mines-bet" value="100" min="10">
                    <div class="bet-presets">
                        <button class="preset" onclick="setBet('mines-bet', 0.5)">½</button>
                        <button class="preset" onclick="setBet('mines-bet', 2)">×2</button>
                        <button class="preset" onclick="setBetMax('mines-bet')">Max</button>
                        <button class="preset" onclick="setBet('mines-bet', 0)">Min</button>
                    </div>
                    <div class="field-label">Количество мин</div>
                    <input type="number" class="field" id="mines-count" value="5" min="1" max="24">
                    <div style="margin-top:16px;">
                        <div class="info-row"><span class="k">Множитель</span><span class="v gold" id="mines-multi">×1.00</span></div>
                        <div class="info-row"><span class="k">Открыто</span><span class="v" id="mines-opened">0 / 25</span></div>
                        <div class="info-row"><span class="k">Возможный выигрыш</span><span class="v green" id="mines-profit">0.00 ₽</span></div>
                    </div>
                    <div style="margin-top:20px;display:flex;flex-direction:column;gap:8px;">
                        <button class="btn-primary" id="mines-start" onclick="startMines()">Начать игру</button>
                        <button class="btn-primary btn-green" id="mines-cashout" onclick="cashoutMines()" disabled>Забрать выигрыш</button>
                    </div>
                </div>
                <div class="game-stage">
                    <div class="mines-board" id="mines-board"></div>
                </div>
            </div>
        </div>

        <!-- DICE -->
        <div class="game-view" id="view-dice">
            <div class="game-panel">
                <div class="game-sidebar">
                    <div class="field-label">Сумма ставки</div>
                    <input type="number" class="field" id="dice-bet" value="100" min="10">
                    <div class="bet-presets">
                        <button class="preset" onclick="setBet('dice-bet', 0.5)">½</button>
                        <button class="preset" onclick="setBet('dice-bet', 2)">×2</button>
                        <button class="preset" onclick="setBetMax('dice-bet')">Max</button>
                        <button class="preset" onclick="setBet('dice-bet', 0)">Min</button>
                    </div>
                    <div class="field-label">Выберите число (1-5)</div>
                    <div class="dice-choices" style="margin-bottom:0;">
                        <div class="dice-choice selected" onclick="selectDiceNumber(1, this)">1</div>
                        <div class="dice-choice" onclick="selectDiceNumber(2, this)">2</div>
                        <div class="dice-choice" onclick="selectDiceNumber(3, this)">3</div>
                        <div class="dice-choice" onclick="selectDiceNumber(4, this)">4</div>
                        <div class="dice-choice" onclick="selectDiceNumber(5, this)">5</div>
                    </div>
                    <div style="margin-top:16px;">
                        <div class="info-row"><span class="k">Шанс победы</span><span class="v" id="dice-chance">20.00%</span></div>
                        <div class="info-row"><span class="k">Множитель</span><span class="v gold" id="dice-multi">×4.95</span></div>
                        <div class="info-row"><span class="k">Возможный выигрыш</span><span class="v green" id="dice-profit">495.00 ₽</span></div>
                    </div>
                    <button class="btn-primary" style="margin-top:20px;" onclick="rollDice()">Бросить кубик</button>
                </div>
                <div class="game-stage">
                    <div class="dice-stage">
                        <div class="dice-result-box">
                            <div class="dice-number" id="dice-result">—</div>
                        </div>
                        <div class="dice-info-box">
                            <div style="font-size:11px;color:var(--dim);text-transform:uppercase;letter-spacing:1px;margin-bottom:8px;">Правила</div>
                            <div style="font-size:13px;color:var(--text);line-height:1.6;">
                                Выберите число от 1 до 5. Если выпадет ваше число — выигрыш ×4.95. Шанс угадать: 20%.
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ROULETTE -->
        <div class="game-view" id="view-roulette">
            <div class="game-panel" style="grid-template-columns: 340px 1fr;">
                <div class="game-sidebar">
                    <div class="field-label">Сумма фишки</div>
                    <input type="number" class="field" id="roul-chip" value="100" min="10">
                    <div class="bet-presets">
                        <button class="preset" onclick="setChip(10)">10</button>
                        <button class="preset" onclick="setChip(50)">50</button>
                        <button class="preset" onclick="setChip(100)">100</button>
                        <button class="preset" onclick="setChip(500)">500</button>
                        <button class="preset" onclick="setChip(1000)">1K</button>
                        <button class="preset" onclick="setChip(5000)">5K</button>
                        <button class="preset" onclick="setChip(10000)">10K</button>
                        <button class="preset" onclick="setChipMax()">Max</button>
                    </div>
                    
                    <div style="margin-top:16px;">
                        <div class="info-row"><span class="k">Последний результат</span><span class="v gold" id="roul-last">—</span></div>
                        <div class="info-row"><span class="k">Общая ставка</span><span class="v gold" id="roul-total-bet">0 ₽</span></div>
                        <div class="info-row"><span class="k">Возможный выигрыш</span><span class="v green" id="roul-potential-win">0 ₽</span></div>
                    </div>
                    
                    <div style="margin-top:20px;display:flex;flex-direction:column;gap:8px;">
                        <button class="btn-primary" id="roul-spin-btn" onclick="spinRoulette()">🎰 Крутить</button>
                        <button class="btn-primary btn-red" onclick="clearAllBets()">✕ Очистить ставки</button>
                    </div>
                    
                    <div class="bets-panel" id="bets-panel">
                        <h4>Ваши ставки</h4>
                        <div id="bets-list" style="color:var(--dim);font-size:12px;text-align:center;padding:10px;">Нет ставок. Кликайте по столу.</div>
                    </div>
                    
                    <div style="margin-top:16px;padding:12px;background:var(--bg-0);border-radius:8px;border:1px solid var(--line);font-size:11px;color:var(--dim);line-height:1.6;">
                        <b style="color:var(--gold);">Выплаты:</b><br>
                        • Число (×36) • Красное/Чёрное (×2)<br>
                        • Чёт/Нечет (×2) • 1-18/19-36 (×2)<br>
                        • Дюжина/Колонка (×3)
                    </div>
                </div>
                <div class="game-stage" style="min-height:auto;padding:20px;">
                    <div class="roulette-stage">
                        <div class="roulette-wheel-wrap">
                            <div class="roulette-wheel-container">
                                <div class="wheel-pointer"></div>
                                <div class="roulette-wheel" id="roul-wheel"></div>
                                <!-- ШАРИК -->
                                <div class="wheel-ball-orbit" id="roul-ball-orbit">
                                    <div class="wheel-ball" id="roul-ball"></div>
                                </div>
                                <div class="wheel-center">GR</div>
                            </div>
                        </div>
                        
                        <div class="roulette-result" id="roul-result-box" style="display:none;">
                            <span style="color:var(--dim);font-size:12px;text-transform:uppercase;letter-spacing:1px;">Выпало:</span>
                            <span class="result-number" id="roul-result-num">0</span>
                            <span id="roul-result-text" style="font-weight:700;"></span>
                        </div>
                        
                        <div class="bet-table">
                            <div class="bet-grid" id="bet-grid"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- SCRATCH -->
        <div class="game-view" id="view-cards">
            <div class="game-panel">
                <div class="game-sidebar">
                    <div class="field-label">Сумма ставки</div>
                    <input type="number" class="field" id="cards-bet" value="100" min="10">
                    <div class="bet-presets">
                        <button class="preset" onclick="setBet('cards-bet', 0.5)">½</button>
                        <button class="preset" onclick="setBet('cards-bet', 2)">×2</button>
                        <button class="preset" onclick="setBetMax('cards-bet')">Max</button>
                        <button class="preset" onclick="setBet('cards-bet', 0)">Min</button>
                    </div>
                    <div style="margin-top:16px;">
                        <div class="info-row"><span class="k">Совпадений найдено</span><span class="v gold" id="cards-match">0 / 4</span></div>
                        <div class="info-row"><span class="k">Карточек открыто</span><span class="v" id="cards-opened">0 / 16</span></div>
                        <div class="info-row"><span class="k">Возможный выигрыш</span><span class="v green" id="cards-profit">0.00 ₽</span></div>
                    </div>
                    <div style="margin-top:20px;display:flex;flex-direction:column;gap:8px;">
                        <button class="btn-primary" id="cards-start" onclick="startCards()">Купить скретч-карту</button>
                        <button class="btn-primary btn-green" id="cards-cashout" onclick="cashoutCards()" disabled>Забрать выигрыш</button>
                    </div>
                    <div style="margin-top:20px;padding:14px;background:var(--bg-0);border-radius:8px;border:1px solid var(--line);">
                        <div style="font-size:11px;color:var(--dim);text-transform:uppercase;letter-spacing:1px;margin-bottom:10px;">Правила</div>
                        <div style="font-size:12px;color:var(--text);line-height:1.6;">
                            Открывай карточки <b style="color:var(--gold);">сколько хочешь</b>. Найди <b style="color:var(--gold);">4 одинаковых</b> символа — и забирай выигрыш.
                        </div>
                    </div>
                </div>
                <div class="game-stage">
                    <div class="cards-stage">
                        <div class="match-bar" id="match-bar">
                            <span class="match-bar-label">Совпадения:</span>
                            <div class="match-dot" id="mdot-0">1</div>
                            <div class="match-dot" id="mdot-1">2</div>
                            <div class="match-dot" id="mdot-2">3</div>
                            <div class="match-dot" id="mdot-3">4</div>
                        </div>
                        <div class="cards-grid" id="cards-grid"></div>
                        <div class="legend" id="cards-legend"></div>
                    </div>
                </div>
            </div>
        </div>

        <!-- CRASH -->
        <div class="game-view" id="view-crash">
            <div class="game-panel">
                <div class="game-sidebar">
                    <div class="field-label">Сумма ставки</div>
                    <input type="number" class="field" id="crash-bet" value="100" min="10">
                    <div class="bet-presets">
                        <button class="preset" onclick="setBet('crash-bet', 0.5)">½</button>
                        <button class="preset" onclick="setBet('crash-bet', 2)">×2</button>
                        <button class="preset" onclick="setBetMax('crash-bet')">Max</button>
                        <button class="preset" onclick="setBet('crash-bet', 0)">Min</button>
                    </div>
                    <div class="field-label">Авто-вывод на ×</div>
                    <input type="number" class="field" id="crash-auto" value="2.00" min="1.01" step="0.01">
                    <div style="margin-top:16px;">
                        <div class="info-row"><span class="k">Статус</span><span class="v gold" id="crash-status-text">Ожидание ставки</span></div>
                        <div class="info-row"><span class="k">Ваша ставка</span><span class="v" id="crash-bet-display">—</span></div>
                        <div class="info-row"><span class="k">Возможный выигрыш</span><span class="v green" id="crash-profit">0.00 ₽</span></div>
                    </div>
                    <div style="margin-top:20px;display:flex;flex-direction:column;gap:8px;">
                        <button class="btn-primary" id="crash-bet-btn" onclick="placeCrashBet()">🚀 Сделать ставку</button>
                        <button class="btn-primary btn-green" id="crash-cashout-btn" onclick="cashoutCrash()" disabled>💰 Забрать выигрыш</button>
                    </div>
                    <div style="margin-top:20px;padding:14px;background:var(--bg-0);border-radius:8px;border:1px solid var(--line);">
                        <div style="font-size:11px;color:var(--dim);text-transform:uppercase;letter-spacing:1px;margin-bottom:10px;">Правила</div>
                        <div style="font-size:12px;color:var(--text);line-height:1.6;">
                            Нажми <b style="color:var(--gold);">«Сделать ставку»</b> — ракета стартует. Множитель растёт — успей нажать <b style="color:var(--gold);">«Забрать»</b> до взрыва.
                        </div>
                    </div>
                </div>
                <div class="game-stage">
                    <div class="crash-stage">
                        <div class="crash-display">
                            <div class="crash-status idle" id="crash-status-badge">Ожидание ставки</div>
                            <canvas class="crash-canvas" id="crash-canvas"></canvas>
                            <div class="crash-multi idle" id="crash-multi">Нажми «Сделать ставку»<br>чтобы запустить ракету 🚀</div>
                        </div>
                        <div class="field-label" style="margin-top:8px;">История раундов</div>
                        <div class="crash-history" id="crash-history"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="sidebar">
        <div class="promo">
            <div class="promo-tag">БОНУС</div>
            <h4>+100 000 ₽ на старт</h4>
            <p>Демо-баланс для игры. Пополняйте в один клик, играйте без ограничений.</p>
        </div>

        <div class="side-card">
            <h3><span class="live-dot"></span> Live выигрыши</h3>
            <div class="live-feed" id="live-feed"></div>
        </div>

        <div class="side-card">
            <h3>Статистика</h3>
            <div class="info-row"><span class="k">Всего игр</span><span class="v" id="stat-games">0</span></div>
            <div class="info-row"><span class="k">Побед</span><span class="v green" id="stat-wins">0</span></div>
            <div class="info-row"><span class="k">Поражений</span><span class="v" style="color:var(--red);" id="stat-losses">0</span></div>
            <div class="info-row"><span class="k">Общий профит</span><span class="v gold" id="stat-profit">0 ₽</span></div>
        </div>
    </div>
</div>

<div class="modal-bg" id="modal">
    <div class="modal-box">
        <h2>Пополнение баланса</h2>
        <p class="sub">Выберите способ и сумму для пополнения демо-счёта</p>
        <div class="field-label">Способ оплаты</div>
        <div class="pay-methods">
            <div class="pay-method active" onclick="selectPay(this)"><div class="pay-icon" style="background:#27ae60;">₽</div><div>Банковская карта</div></div>
            <div class="pay-method" onclick="selectPay(this)"><div class="pay-icon" style="background:#f7931a;">₿</div><div>Криптовалюта</div></div>
            <div class="pay-method" onclick="selectPay(this)"><div class="pay-icon" style="background:#0073e6;">P</div><div>СБП</div></div>
            <div class="pay-method" onclick="selectPay(this)"><div class="pay-icon" style="background:#8e44ad;">Q</div><div>QIWI</div></div>
        </div>
        <div class="field-label">Сумма</div>
        <div class="amount-grid">
            <button class="amt-btn" onclick="doDeposit(1000)">+1 000 ₽</button>
            <button class="amt-btn" onclick="doDeposit(5000)">+5 000 ₽</button>
            <button class="amt-btn" onclick="doDeposit(10000)">+10 000 ₽</button>
            <button class="amt-btn" onclick="doDeposit(50000)">+50 000 ₽</button>
            <button class="amt-btn" onclick="doDeposit(100000)">+100 000 ₽</button>
            <button class="amt-btn" onclick="doDeposit(500000)">+500 000 ₽</button>
        </div>
        <div class="modal-actions">
            <button class="btn-ghost" onclick="closeModal()">Отмена</button>
            <button class="btn-primary" onclick="doDeposit(10000)">Пополнить</button>
        </div>
    </div>
</div>

<div class="toast" id="toast">
    <div class="toast-icon" id="toast-icon">✓</div>
    <div class="toast-text" id="toast-text">Уведомление</div>
</div>

<div class="confetti-container" id="confetti-container"></div>

<script>
// ============ STATE ============
let balance = 100000;
try {
    const stored = localStorage.getItem('gr_balance');
    if (stored !== null && !isNaN(parseFloat(stored))) {
        balance = parseFloat(stored);
        if (balance <= 0) balance = 100000;
    }
} catch(e) {}

let stats = { games: 0, wins: 0, losses: 0, profit: 0 };
try {
    const s = localStorage.getItem('gr_stats');
    if (s) stats = JSON.parse(s);
} catch(e) {}

const balanceEl = document.getElementById('balance');

function fmt(n) { return n.toLocaleString('ru-RU', { minimumFractionDigits: 2, maximumFractionDigits: 2 }); }
function updateBalance(delta) {
    balance += delta;
    if (balance < 0) balance = 0;
    balanceEl.textContent = fmt(balance);
    try { localStorage.setItem('gr_balance', balance); } catch(e) {}
}
function updateStats(win, amount) {
    stats.games++;
    if (win) { stats.wins++; stats.profit += amount; }
    else { stats.losses++; stats.profit -= amount; }
    try { localStorage.setItem('gr_stats', JSON.stringify(stats)); } catch(e) {}
    document.getElementById('stat-games').textContent = stats.games;
    document.getElementById('stat-wins').textContent = stats.wins;
    document.getElementById('stat-losses').textContent = stats.losses;
    document.getElementById('stat-profit').textContent = (stats.profit >= 0 ? '+' : '') + fmt(stats.profit) + ' ₽';
    document.getElementById('stat-profit').style.color = stats.profit >= 0 ? 'var(--green)' : 'var(--red)';
}
balanceEl.textContent = fmt(balance);
document.getElementById('stat-games').textContent = stats.games;
document.getElementById('stat-wins').textContent = stats.wins;
document.getElementById('stat-losses').textContent = stats.losses;
document.getElementById('stat-profit').textContent = (stats.profit >= 0 ? '+' : '') + fmt(stats.profit) + ' ₽';
document.getElementById('stat-profit').style.color = stats.profit >= 0 ? 'var(--green)' : 'var(--red)';

// ============ AUDIO ============
let audioCtx;
function beep(freq, dur, type = 'sine', vol = 0.1) {
    try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type; osc.frequency.value = freq;
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
        osc.connect(gain); gain.connect(audioCtx.destination);
        osc.start(); osc.stop(audioCtx.currentTime + dur);
    } catch(e) {}
}
function soundWin() { beep(600, 0.1); setTimeout(() => beep(800, 0.1), 100); setTimeout(() => beep(1000, 0.2), 200); }
function soundLose() { beep(200, 0.2, 'sawtooth', 0.08); }
function soundClick() { beep(500, 0.05, 'square', 0.05); }
function soundFlip() { beep(800, 0.08, 'triangle', 0.06); }
function soundFake() { beep(150, 0.2, 'sawtooth', 0.1); }
function soundChip() { beep(1200, 0.05, 'sine', 0.08); }
function soundBallTick() { beep(1800, 0.02, 'sine', 0.04); }
function soundBallDrop() { 
    beep(300, 0.1, 'sine', 0.1);
    setTimeout(() => beep(500, 0.1, 'sine', 0.08), 100);
}
function soundTransform() {
    [300, 450, 600, 800, 1000, 1200].forEach((f, i) => {
        setTimeout(() => beep(f, 0.15, 'sine', 0.1), i * 80);
    });
}
function soundGrandWin() {
    [523, 659, 784, 1047].forEach((f, i) => setTimeout(() => beep(f, 0.2, 'sine', 0.12), i * 120));
}

// ============ TOAST ============
let toastTimer;
function toast(text, type = 'win') {
    const t = document.getElementById('toast');
    const icon = document.getElementById('toast-icon');
    const txt = document.getElementById('toast-text');
    t.className = 'toast ' + type;
    icon.textContent = type === 'win' ? '✓' : '✕';
    txt.textContent = text;
    t.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => t.classList.remove('show'), 3500);
}

// ============ CONFETTI ============
function launchConfetti(count = 80) {
    const container = document.getElementById('confetti-container');
    const colors = ['#f5c542', '#ea3943', '#16c784', '#3b82f6', '#a855f7', '#fbbf24'];
    for (let i = 0; i < count; i++) {
        const c = document.createElement('div');
        c.className = 'confetti';
        c.style.left = Math.random() * 100 + 'vw';
        c.style.background = colors[Math.floor(Math.random() * colors.length)];
        c.style.animationDuration = (2 + Math.random() * 2) + 's';
        c.style.animationDelay = Math.random() * 0.5 + 's';
        c.style.width = (6 + Math.random() * 8) + 'px';
        c.style.height = (6 + Math.random() * 8) + 'px';
        c.style.borderRadius = Math.random() > 0.5 ? '50%' : '0';
        container.appendChild(c);
        setTimeout(() => c.remove(), 5000);
    }
}

// ============ NAV ============
function switchGame(id, btn) {
    document.querySelectorAll('.game-view').forEach(v => v.classList.remove('active'));
    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
    document.getElementById('view-' + id).classList.add('active');
    btn.classList.add('active');
    soundClick();
    if (id === 'crash') {
        setTimeout(() => {
            resizeCrashCanvas();
            drawCrashFrame();
        }, 50);
    }
}

// ============ BET HELPERS ============
function setBet(fieldId, mult) {
    const el = document.getElementById(fieldId);
    const cur = parseFloat(el.value) || 0;
    if (mult === 0) el.value = 10;
    else el.value = Math.max(10, Math.floor(cur * mult));
    if (fieldId === 'dice-bet') updateDiceUI();
    if (fieldId === 'crash-bet') updateCrashUI();
}
function setBetMax(fieldId) {
    document.getElementById(fieldId).value = Math.floor(balance);
    if (fieldId === 'dice-bet') updateDiceUI();
    if (fieldId === 'crash-bet') updateCrashUI();
}

// ============ MODAL ============
function openModal() { document.getElementById('modal').classList.add('active'); }
function closeModal() { document.getElementById('modal').classList.remove('active'); }
function selectPay(el) {
    document.querySelectorAll('.pay-method').forEach(p => p.classList.remove('active'));
    el.classList.add('active');
}
function doDeposit(amount) {
    updateBalance(amount);
    closeModal();
    toast('Баланс пополнен на ' + fmt(amount) + ' ₽', 'win');
}
document.getElementById('modal').addEventListener('click', e => { if (e.target.id === 'modal') closeModal(); });

// ============ LIVE FEED ============
const fakeNames = ['Алексей', 'Мария', 'Дмитрий', 'Анна', 'Сергей', 'Ольга', 'Иван', 'Екатерина', 'Николай', 'Татьяна', 'Павел', 'Юлия', 'Андрей', 'Виктория', 'Максим'];
const fakeGames = ['Mines', 'Dice', 'Roulette', 'Scratch', 'Crash'];
const fakeColors = ['#3b82f6', '#a855f7', '#ec4899', '#f59e0b', '#10b981', '#ef4444', '#6366f1'];

function addLiveItem() {
    const feed = document.getElementById('live-feed');
    const name = fakeNames[Math.floor(Math.random() * fakeNames.length)];
    const game = fakeGames[Math.floor(Math.random() * fakeGames.length)];
    const amount = (Math.floor(Math.random() * 500) + 10) * (Math.random() > 0.3 ? 1 : 10);
    const color = fakeColors[Math.floor(Math.random() * fakeColors.length)];
    const item = document.createElement('div');
    item.className = 'live-item';
    item.innerHTML = `
        <div class="live-avatar" style="background:linear-gradient(135deg, ${color}, ${color}88);">${name[0]}</div>
        <div class="live-info">
            <div class="live-name">${name}</div>
            <div class="live-game">${game}</div>
        </div>
        <div class="live-win">+${amount.toLocaleString('ru-RU')} ₽</div>
    `;
    feed.insertBefore(item, feed.firstChild);
    while (feed.children.length > 15) feed.removeChild(feed.lastChild);
}
for (let i = 0; i < 8; i++) addLiveItem();
setInterval(addLiveItem, 4000);

// ============ MINES ============
let mines = { active: false, grid: [], opened: 0, bet: 0, minesCount: 0, multi: 1 };

function minesMulti(opened, minesCount) {
    const safe = 25 - minesCount;
    let m = 1;
    for (let i = 0; i < opened; i++) m *= (25 - i) / (safe - i);
    return m * 0.97;
}

function startMines() {
    const bet = parseFloat(document.getElementById('mines-bet').value);
    const mc = parseInt(document.getElementById('mines-count').value);
    if (isNaN(bet) || bet < 10) return toast('Минимальная ставка: 10 ₽', 'lose');
    if (bet > balance) return toast('Недостаточно средств', 'lose');
    if (isNaN(mc) || mc < 1 || mc > 24) return toast('Мин: 1, Макс: 24', 'lose');

    updateBalance(-bet);
    mines = { active: true, grid: Array(25).fill('safe'), opened: 0, bet: bet, minesCount: mc, multi: 1 };

    let placed = 0;
    while (placed < mc) {
        const idx = Math.floor(Math.random() * 25);
        if (mines.grid[idx] === 'safe') { mines.grid[idx] = 'mine'; placed++; }
    }

    renderMines();
    document.getElementById('mines-start').disabled = true;
    document.getElementById('mines-cashout').disabled = true;
    updateMinesInfo();
    soundClick();
}

function renderMines() {
    const board = document.getElementById('mines-board');
    board.innerHTML = '';
    for (let i = 0; i < 25; i++) {
        const t = document.createElement('div');
        t.className = 'mine-tile';
        t.dataset.idx = i;
        t.innerHTML = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" style="color:var(--dim);opacity:0.4;"><circle cx="12" cy="12" r="3"/></svg>`;
        t.onclick = () => clickMine(i, t);
        board.appendChild(t);
    }
}

function clickMine(idx, el) {
    if (!mines.active || el.classList.contains('revealed')) return;
    el.classList.add('revealed');
    soundClick();

    if (mines.grid[idx] === 'mine') {
        el.classList.add('bomb');
        el.innerHTML = `<svg viewBox="0 0 24 24" fill="white"><circle cx="12" cy="12" r="8"/></svg>`;
        endMines(false);
    } else {
        el.classList.add('gem');
        el.innerHTML = `<svg viewBox="0 0 24 24" fill="white"><polygon points="12,2 22,9 18,22 6,22 2,9"/></svg>`;
        mines.opened++;
        mines.multi = minesMulti(mines.opened, mines.minesCount);
        document.getElementById('mines-cashout').disabled = false;
        updateMinesInfo();
        beep(400 + mines.opened * 50, 0.08, 'sine', 0.08);
    }
}

function updateMinesInfo() {
    document.getElementById('mines-multi').textContent = '×' + mines.multi.toFixed(2);
    document.getElementById('mines-opened').textContent = mines.opened + ' / 25';
    document.getElementById('mines-profit').textContent = fmt(mines.bet * mines.multi) + ' ₽';
}

function cashoutMines() {
    if (!mines.active || mines.opened === 0) return;
    endMines(true);
}

function endMines(won) {
    mines.active = false;
    document.getElementById('mines-start').disabled = false;
    document.getElementById('mines-cashout').disabled = true;

    if (won) {
        const win = mines.bet * mines.multi;
        updateBalance(win);
        updateStats(true, win - mines.bet);
        toast('Выигрыш: +' + fmt(win) + ' ₽', 'win');
        soundWin();
    } else {
        updateStats(false, mines.bet);
        toast('Бум! -' + fmt(mines.bet) + ' ₽', 'lose');
        soundLose();
        document.querySelectorAll('.mine-tile').forEach((t, i) => {
            if (mines.grid[i] === 'mine' && !t.classList.contains('revealed')) {
                t.classList.add('revealed', 'bomb');
                t.innerHTML = `<svg viewBox="0 0 24 24" fill="white"><circle cx="12" cy="12" r="8"/></svg>`;
            }
        });
    }
}
renderMines();

// ============ DICE ============
let diceSelected = 1;
function selectDiceNumber(n, el) {
    document.querySelectorAll('.dice-choice').forEach(c => c.classList.remove('selected'));
    el.classList.add('selected');
    diceSelected = n;
    updateDiceUI();
    soundClick();
}
function updateDiceUI() {
    const chance = 20;
    const multi = 4.95;
    const bet = parseFloat(document.getElementById('dice-bet').value) || 0;
    document.getElementById('dice-chance').textContent = chance.toFixed(2) + '%';
    document.getElementById('dice-multi').textContent = '×' + multi.toFixed(2);
    document.getElementById('dice-profit').textContent = fmt(bet * multi) + ' ₽';
}
document.getElementById('dice-bet').addEventListener('input', updateDiceUI);
updateDiceUI();

function rollDice() {
    const bet = parseFloat(document.getElementById('dice-bet').value);
    if (isNaN(bet) || bet < 10) return toast('Минимальная ставка: 10 ₽', 'lose');
    if (bet > balance) return toast('Недостаточно средств', 'lose');

    updateBalance(-bet);
    const roll = Math.floor(Math.random() * 5) + 1;
    const resEl = document.getElementById('dice-result');
    resEl.classList.add('rolling');
    setTimeout(() => resEl.classList.remove('rolling'), 600);
    resEl.textContent = roll;

    if (roll === diceSelected) {
        const win = bet * 4.95;
        updateBalance(win);
        updateStats(true, win - bet);
        resEl.className = 'dice-number win';
        toast('Выпало ' + roll + '. Выигрыш: +' + fmt(win) + ' ₽', 'win');
        soundWin();
    } else {
        updateStats(false, bet);
        resEl.className = 'dice-number lose';
        toast('Выпало ' + roll + '. Проигрыш: -' + fmt(bet) + ' ₽', 'lose');
        soundLose();
    }
}

// ============ ROULETTE ============
const ROULETTE_WHEEL_ORDER = [0, 32, 15, 19, 4, 21, 2, 25, 17, 34, 6, 27, 13, 36, 11, 30, 8, 23, 10, 5, 24, 16, 33, 1, 20, 14, 31, 9, 22, 18, 29, 7, 28, 12, 35, 3, 26];
const RED_NUMBERS = [1, 3, 5, 7, 9, 12, 14, 16, 18, 19, 21, 23, 25, 27, 30, 32, 34, 36];

function getColor(n) {
    if (n === 0) return 'green';
    return RED_NUMBERS.includes(n) ? 'red' : 'black';
}

let roul = {
    bets: {},
    spinning: false,
    currentRotation: 0,
    ballRotation: 0,
    history: []
};

function buildRouletteWheel() {
    const wheel = document.getElementById('roul-wheel');
    const n = ROULETTE_WHEEL_ORDER.length;
    const sliceAngle = 360 / n;
    
    let svg = `<svg viewBox="-170 -170 340 340" style="width:100%;height:100%;transform:rotate(-90deg);">`;
    
    svg += `<circle cx="0" cy="0" r="165" fill="#1a1a1a" stroke="#f5c542" stroke-width="2"/>`;
    
    ROULETTE_WHEEL_ORDER.forEach((num, i) => {
        const startAngle = i * sliceAngle;
        const endAngle = (i + 1) * sliceAngle;
        const startRad = (startAngle * Math.PI) / 180;
        const endRad = (endAngle * Math.PI) / 180;
        
        const x1 = Math.cos(startRad) * 160;
        const y1 = Math.sin(startRad) * 160;
        const x2 = Math.cos(endRad) * 160;
        const y2 = Math.sin(endRad) * 160;
        
        const color = getColor(num);
        let fill = '#1f2937';
        if (color === 'red') fill = '#b91c1c';
        else if (color === 'green') fill = '#047857';
        
        const largeArc = sliceAngle > 180 ? 1 : 0;
        
        svg += `<path d="M 0 0 L ${x1} ${y1} A 160 160 0 ${largeArc} 1 ${x2} ${y2} Z" 
                 fill="${fill}" stroke="#f5c542" stroke-width="0.5"/>`;
        
        const midAngle = ((startAngle + endAngle) / 2) * Math.PI / 180;
        const textR = 130;
        const tx = Math.cos(midAngle) * textR;
        const ty = Math.sin(midAngle) * textR;
        const textRotation = (startAngle + endAngle) / 2 + 90;
        
        svg += `<text x="${tx}" y="${ty}" 
                 fill="white" 
                 font-size="14" 
                 font-weight="900" 
                 text-anchor="middle" 
                 dominant-baseline="middle"
                 transform="rotate(${textRotation}, ${tx}, ${ty})">${num}</text>`;
    });
    
    svg += `<circle cx="0" cy="0" r="55" fill="#0a0a0a" stroke="#f5c542" stroke-width="2"/>`;
    svg += `<circle cx="0" cy="0" r="45" fill="url(#centerGrad)"/>`;
    svg += `<defs><radialGradient id="centerGrad">
        <stop offset="0%" stop-color="#3a3a3a"/>
        <stop offset="100%" stop-color="#0a0a0a"/>
    </radialGradient></defs>`;
    
    svg += `</svg>`;
    wheel.innerHTML = svg;
}

function buildBetTable() {
    const grid = document.getElementById('bet-grid');
    grid.innerHTML = '';
    
    const zeroCell = createBetCell({
        type: 'number',
        numbers: [0],
        label: '0',
        payout: 36,
        colorClass: 'green-cell',
        style: 'grid-row: span 3;'
    });
    grid.appendChild(zeroCell);
    
    for (let col = 0; col < 12; col++) {
        const baseNum = col * 3 + 1;
        
        const topNum = baseNum + 2;
        grid.appendChild(createBetCell({
            type: 'number',
            numbers: [topNum],
            label: String(topNum),
            payout: 36,
            colorClass: getColor(topNum) === 'red' ? 'red-cell' : 'black-cell',
            style: 'grid-row: 1;'
        }));
        
        const midNum = baseNum + 1;
        grid.appendChild(createBetCell({
            type: 'number',
            numbers: [midNum],
            label: String(midNum),
            payout: 36,
            colorClass: getColor(midNum) === 'red' ? 'red-cell' : 'black-cell',
            style: 'grid-row: 2;'
        }));
        
        grid.appendChild(createBetCell({
            type: 'number',
            numbers: [baseNum],
            label: String(baseNum),
            payout: 36,
            colorClass: getColor(baseNum) === 'red' ? 'red-cell' : 'black-cell',
            style: 'grid-row: 3;'
        }));
    }
    
    for (let row = 0; row < 3; row++) {
        const nums = [];
        for (let col = 0; col < 12; col++) {
            nums.push(col * 3 + 1 + (2 - row));
        }
        grid.appendChild(createBetCell({
            type: 'column',
            numbers: nums,
            label: '2:1',
            payout: 3,
            colorClass: 'outside-cell',
            style: `grid-row: ${row + 1};`
        }));
    }
    
    grid.appendChild(createBetCell({
        type: 'empty',
        label: '',
        style: 'grid-row: 4; grid-column: 1;'
    }));
    
    for (let d = 0; d < 3; d++) {
        const nums = [];
        for (let i = d * 12 + 1; i <= (d + 1) * 12; i++) nums.push(i);
        grid.appendChild(createBetCell({
            type: 'dozen',
            numbers: nums,
            label: ['1-12', '13-24', '25-36'][d],
            payout: 3,
            colorClass: 'outside-cell',
            style: `grid-row: 4; grid-column: ${d * 4 + 2} / span 4;`
        }));
    }
    
    grid.appendChild(createBetCell({
        type: 'empty',
        label: '',
        style: 'grid-row: 5; grid-column: 1;'
    }));
    
    const outsideBets = [
        { type: 'half', numbers: Array.from({length: 18}, (_, i) => i + 1), label: '1-18', payout: 2, col: '2 / span 2' },
        { type: 'parity', numbers: Array.from({length: 36}, (_, i) => i + 1).filter(n => n % 2 === 0), label: 'ЧЁТ', payout: 2, col: '4 / span 2' },
        { type: 'color', numbers: RED_NUMBERS.slice(), label: '◆', payout: 2, colorClass: 'red-cell', col: '6 / span 2' },
        { type: 'color', numbers: Array.from({length: 36}, (_, i) => i + 1).filter(n => !RED_NUMBERS.includes(n) && n !== 0), label: '◆', payout: 2, colorClass: 'black-cell', col: '8 / span 2' },
        { type: 'parity', numbers: Array.from({length: 36}, (_, i) => i + 1).filter(n => n % 2 === 1), label: 'НЕЧЕТ', payout: 2, col: '10 / span 2' },
        { type: 'half', numbers: Array.from({length: 18}, (_, i) => i + 19), label: '19-36', payout: 2, col: '12 / span 2' }
    ];
    
    outsideBets.forEach(b => {
        grid.appendChild(createBetCell({
            type: b.type,
            numbers: b.numbers,
            label: b.label,
            payout: b.payout,
            colorClass: b.colorClass || 'outside-cell',
            style: `grid-row: 5; grid-column: ${b.col};`
        }));
    });
}

function createBetCell(config) {
    const cell = document.createElement('div');
    cell.className = 'bet-cell ' + (config.colorClass || '');
    if (config.style) {
        cell.style.cssText = config.style;
    }
    cell.dataset.type = config.type;
    cell.dataset.numbers = (config.numbers || []).join(',');
    cell.dataset.payout = config.payout || 0;
    
    if (config.type !== 'empty') {
        cell.innerHTML = `<span>${config.label}</span><span class="payout">×${config.payout}</span>`;
        cell.onclick = () => placeBet(cell, config);
    }
    
    return cell;
}

function placeBet(cell, config) {
    if (roul.spinning) {
        toast('Подождите окончания вращения', 'lose');
        return;
    }
    
    const chipAmount = parseFloat(document.getElementById('roul-chip').value) || 0;
    if (chipAmount < 10) return toast('Минимальная фишка: 10 ₽', 'lose');
    if (chipAmount > balance) return toast('Недостаточно средств', 'lose');
    
    const betKey = config.type + '_' + (config.numbers || []).slice().sort((a,b)=>a-b).join('_');
    
    updateBalance(-chipAmount);
    
    if (roul.bets[betKey]) {
        roul.bets[betKey].amount += chipAmount;
    } else {
        roul.bets[betKey] = {
            type: config.type,
            numbers: config.numbers || [],
            payout: config.payout,
            amount: chipAmount,
            cell: cell
        };
    }
    
    updateChipOnCell(cell, roul.bets[betKey].amount);
    
    soundChip();
    updateRouletteUI();
}

function updateChipOnCell(cell, amount) {
    let chip = cell.querySelector('.chip');
    if (!chip) {
        chip = document.createElement('div');
        chip.className = 'chip';
        cell.appendChild(chip);
    }
    if (amount >= 1000) {
        chip.textContent = (amount / 1000).toFixed(amount % 1000 === 0 ? 0 : 1) + 'K';
    } else {
        chip.textContent = amount;
    }
}

function setChip(val) {
    document.getElementById('roul-chip').value = val;
}
function setChipMax() {
    document.getElementById('roul-chip').value = Math.floor(balance);
}

function clearAllBets() {
    if (roul.spinning) return;
    
    let totalReturn = 0;
    for (const key in roul.bets) {
        totalReturn += roul.bets[key].amount;
        const chip = roul.bets[key].cell.querySelector('.chip');
        if (chip) chip.remove();
    }
    
    if (totalReturn > 0) {
        updateBalance(totalReturn);
        toast('Ставки возвращены: +' + fmt(totalReturn) + ' ₽', 'win');
    }
    
    roul.bets = {};
    updateRouletteUI();
}

function updateRouletteUI() {
    let totalBet = 0;
    let potentialWin = 0;
    
    const listEl = document.getElementById('bets-list');
    
    if (Object.keys(roul.bets).length === 0) {
        listEl.innerHTML = '<div style="color:var(--dim);font-size:12px;text-align:center;padding:10px;">Нет ставок. Кликайте по столу.</div>';
    } else {
        listEl.innerHTML = '';
        for (const key in roul.bets) {
            const bet = roul.bets[key];
            totalBet += bet.amount;
            potentialWin += bet.amount * bet.payout;
            
            const item = document.createElement('div');
            item.className = 'bet-item';
            
            let betName = '';
            if (bet.type === 'number') betName = 'Число ' + bet.numbers[0];
            else if (bet.type === 'color') betName = bet.numbers.some(n => RED_NUMBERS.includes(n)) ? '🔴 Красное' : '⚫ Чёрное';
            else if (bet.type === 'parity') betName = bet.numbers[0] % 2 === 0 ? 'Чёт' : 'Нечет';
            else if (bet.type === 'half') betName = bet.numbers[0] <= 18 ? '1-18' : '19-36';
            else if (bet.type === 'dozen') betName = 'Дюжина ' + bet.numbers[0] + '-' + bet.numbers[bet.numbers.length - 1];
            else if (bet.type === 'column') betName = 'Колонка 2:1';
            
            item.innerHTML = `
                <span class="bet-name">${betName} <span style="color:var(--dim);font-size:10px;">×${bet.payout}</span></span>
                <span class="bet-amount">${fmt(bet.amount)} ₽</span>
            `;
            listEl.appendChild(item);
        }
    }
    
    document.getElementById('roul-total-bet').textContent = fmt(totalBet) + ' ₽';
    document.getElementById('roul-potential-win').textContent = fmt(potentialWin) + ' ₽';
}

function spinRoulette() {
    if (roul.spinning) return;
    if (Object.keys(roul.bets).length === 0) {
        return toast('Сделайте хотя бы одну ставку', 'lose');
    }
    
    roul.spinning = true;
    document.getElementById('roul-spin-btn').disabled = true;
    document.getElementById('roul-result-box').style.display = 'none';
    
    const winIdx = Math.floor(Math.random() * ROULETTE_WHEEL_ORDER.length);
    const winNumber = ROULETTE_WHEEL_ORDER[winIdx];
    const winColor = getColor(winNumber);
    
    const sliceAngle = 360 / ROULETTE_WHEEL_ORDER.length;
    const targetAngle = winIdx * sliceAngle + sliceAngle / 2;
    const finalRotation = -(targetAngle);
    
    const fullSpins = 5 + Math.floor(Math.random() * 3);
    const totalRotation = roul.currentRotation + fullSpins * 360 + (finalRotation - (roul.currentRotation % 360));
    
    const wheel = document.getElementById('roul-wheel');
    wheel.classList.add('spinning');
    wheel.style.transform = `rotate(${totalRotation}deg)`;
    roul.currentRotation = totalRotation;
    
    // === АНИМАЦИЯ ШАРИКА ===
    const ballOrbit = document.getElementById('roul-ball-orbit');
    // Шарик крутится в противоположную сторону быстрее, потом замедляется и падает в тот же сектор
    const ballFullSpins = 8 + Math.floor(Math.random() * 3); // 8-10 оборотов шарика
    // Шарик должен остановиться в том же секторе, что и колесо
    // Но колесо повернулось на totalRotation, а шарик крутится в обратную сторону
    // Итоговый угол шарика = -(totalRotation) + дополнительные обороты
    const ballTotalRotation = -(ballFullSpins * 360) + (totalRotation % 360);
    
    ballOrbit.style.transition = 'none';
    ballOrbit.style.transform = `rotate(0deg)`;
    void ballOrbit.offsetWidth;
    ballOrbit.style.transition = 'transform 6s cubic-bezier(0.17, 0.67, 0.21, 0.99)';
    ballOrbit.style.transform = `rotate(${ballTotalRotation}deg)`;
    roul.ballRotation = ballTotalRotation;
    
    // Тиканье шарика при вращении
    let tickCount = 0;
    const tickInterval = setInterval(() => {
        soundBallTick();
        tickCount++;
        if (tickCount > 60) clearInterval(tickInterval);
    }, 90);
    
    // Звук падения шарика
    setTimeout(() => {
        soundBallDrop();
    }, 5200);
    
    setTimeout(() => {
        clearInterval(tickInterval);
        roul.spinning = false;
        wheel.classList.remove('spinning');
        
        processRouletteResult(winNumber, winColor);
    }, 6200);
}

function processRouletteResult(winNumber, winColor) {
    const resultBox = document.getElementById('roul-result-box');
    const resultNum = document.getElementById('roul-result-num');
    const resultText = document.getElementById('roul-result-text');
    
    resultNum.textContent = winNumber;
    resultNum.className = 'result-number ' + winColor;
    
    let colorText = '';
    if (winColor === 'red') colorText = 'Красное';
    else if (winColor === 'black') colorText = 'Чёрное';
    else colorText = 'Зеро';
    
    const parityText = winNumber === 0 ? '' : (winNumber % 2 === 0 ? 'Чёт' : 'Нечет');
    const halfText = winNumber === 0 ? '' : (winNumber <= 18 ? '1-18' : '19-36');
    
    resultText.innerHTML = `<span style="color:var(--dim);font-size:12px;">${colorText}${parityText ? ' • ' + parityText : ''}${halfText ? ' • ' + halfText : ''}</span>`;
    resultBox.style.display = 'block';
    
    document.getElementById('roul-last').textContent = winNumber + ' (' + colorText + ')';
    document.getElementById('roul-last').style.color = winColor === 'red' ? 'var(--red)' : winColor === 'black' ? 'var(--text)' : 'var(--green)';
    
    roul.history.unshift({ num: winNumber, color: winColor });
    if (roul.history.length > 15) roul.history.pop();
    
    let totalWin = 0;
    let totalBet = 0;
    const winningCells = [];
    
    for (const key in roul.bets) {
        const bet = roul.bets[key];
        totalBet += bet.amount;
        
        const isWin = bet.numbers.includes(winNumber);
        if (isWin) {
            const winAmount = bet.amount * bet.payout;
            totalWin += winAmount;
            winningCells.push(bet.cell);
            bet.cell.classList.add('winning');
        }
        
        const chip = bet.cell.querySelector('.chip');
        if (chip) chip.remove();
    }
    
    roul.bets = {};
    
    if (totalWin > 0) {
        updateBalance(totalWin);
        const netProfit = totalWin - totalBet;
        updateStats(true, netProfit);
        
        if (totalWin > totalBet) {
            toast(`🎉 Выигрыш: +${fmt(totalWin)} ₽ (чистыми: +${fmt(netProfit)} ₽)`, 'win');
            soundWin();
            if (totalWin >= totalBet * 10) launchConfetti(80);
        } else {
            toast(`Возврат: +${fmt(totalWin)} ₽ (ставка: ${fmt(totalBet)} ₽)`, 'win');
            soundClick();
        }
    } else {
        updateStats(false, totalBet);
        toast(`Не повезло. -${fmt(totalBet)} ₽`, 'lose');
        soundLose();
    }
    
    setTimeout(() => {
        winningCells.forEach(c => c.classList.remove('winning'));
    }, 2500);
    
    document.getElementById('roul-spin-btn').disabled = false;
    updateRouletteUI();
}

// ============ SCRATCH CARDS ============
const PRIZES = [
    { id: 'coin',    name: 'Монета',  multi: 3,   color: '#f5c542', weight: 35 },
    { id: 'diamond', name: 'Алмаз',   multi: 5,   color: '#3b82f6', weight: 28 },
    { id: 'seven',   name: 'Семёрка', multi: 8,   color: '#ea3943', weight: 18 },
    { id: 'star',    name: 'Звезда',  multi: 15,  color: '#a855f7', weight: 12 },
    { id: 'crown',   name: 'Корона',  multi: 30,  color: '#f59e0b', weight: 5  },
    { id: 'bolt',    name: 'Молния',  multi: 100, color: '#fbbf24', weight: 2  }
];

const prizeImages = {};
function genPrizeImage(prize) {
    const c = document.createElement('canvas');
    c.width = 128; c.height = 128;
    const ctx = c.getContext('2d');
    ctx.clearRect(0, 0, 128, 128);

    const grad = ctx.createRadialGradient(64, 64, 20, 64, 64, 64);
    grad.addColorStop(0, prize.color + '66');
    grad.addColorStop(1, 'transparent');
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, 128, 128);

    ctx.fillStyle = prize.color;
    ctx.lineWidth = 3;
    ctx.lineJoin = 'round';

    switch (prize.id) {
        case 'coin':
            ctx.beginPath(); ctx.arc(64, 64, 40, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#1a1a1a';
            ctx.font = 'bold 44px Arial';
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            ctx.fillText('₽', 64, 66);
            break;
        case 'diamond':
            ctx.beginPath();
            ctx.moveTo(64, 20); ctx.lineTo(100, 55);
            ctx.lineTo(64, 108); ctx.lineTo(28, 55);
            ctx.closePath(); ctx.fill();
            ctx.strokeStyle = 'rgba(255,255,255,0.4)'; ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(28, 55); ctx.lineTo(100, 55);
            ctx.moveTo(64, 20); ctx.lineTo(64, 108);
            ctx.stroke();
            break;
        case 'seven':
            ctx.font = 'bold 96px Arial';
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            ctx.fillText('7', 64, 68);
            ctx.strokeStyle = 'rgba(255,255,255,0.5)'; ctx.lineWidth = 2;
            ctx.strokeText('7', 64, 68);
            break;
        case 'star':
            const pts = [];
            for (let i = 0; i < 10; i++) {
                const a = (Math.PI / 5) * i - Math.PI / 2;
                const r = i % 2 === 0 ? 48 : 20;
                pts.push([64 + Math.cos(a) * r, 64 + Math.sin(a) * r]);
            }
            ctx.beginPath();
            ctx.moveTo(pts[0][0], pts[0][1]);
            for (let i = 1; i < pts.length; i++) ctx.lineTo(pts[i][0], pts[i][1]);
            ctx.closePath(); ctx.fill();
            break;
        case 'crown':
            ctx.beginPath();
            ctx.moveTo(20, 85); ctx.lineTo(30, 40);
            ctx.lineTo(48, 65); ctx.lineTo(64, 25);
            ctx.lineTo(80, 65); ctx.lineTo(98, 40);
            ctx.lineTo(108, 85); ctx.closePath(); ctx.fill();
            ctx.fillRect(20, 85, 88, 15);
            ctx.fillStyle = '#fff';
            ctx.beginPath(); ctx.arc(30, 40, 5, 0, Math.PI * 2); ctx.fill();
            ctx.beginPath(); ctx.arc(64, 25, 5, 0, Math.PI * 2); ctx.fill();
            ctx.beginPath(); ctx.arc(98, 40, 5, 0, Math.PI * 2); ctx.fill();
            break;
        case 'bolt':
            ctx.beginPath();
            ctx.moveTo(72, 15); ctx.lineTo(35, 70);
            ctx.lineTo(58, 70); ctx.lineTo(48, 115);
            ctx.lineTo(95, 50); ctx.lineTo(68, 50);
            ctx.closePath(); ctx.fill();
            break;
    }
    return c.toDataURL();
}
PRIZES.forEach(p => prizeImages[p.id] = genPrizeImage(p));

function renderLegend() {
    const el = document.getElementById('cards-legend');
    el.innerHTML = PRIZES.map(p => `
        <div class="legend-item">
            <img src="${prizeImages[p.id]}" alt="${p.name}">
            <div>
                <div class="n">${p.name}</div>
                <div class="m">×${p.multi}</div>
            </div>
        </div>
    `).join('');
}
renderLegend();

function pickPrize() {
    const total = PRIZES.reduce((s, p) => s + p.weight, 0);
    let r = Math.random() * total;
    for (const p of PRIZES) {
        r -= p.weight;
        if (r <= 0) return p;
    }
    return PRIZES[0];
}

function pickFakePrize(realId) {
    const others = PRIZES.filter(p => p.id !== realId);
    return others[Math.floor(Math.random() * others.length)];
}

let cards = {
    active: false, items: [], opened: 0, matchCount: 0,
    winPrize: null, bet: 0, busy: false, finished: false
};

function resetMatchBar() {
    for (let i = 0; i < 4; i++) {
        const dot = document.getElementById('mdot-' + i);
        dot.className = 'match-dot';
        dot.textContent = i + 1;
    }
}

function fillMatchDot(idx) {
    const dot = document.getElementById('mdot-' + idx);
    if (dot) {
        dot.classList.add('filled');
        dot.textContent = '✓';
    }
}

function startCards() {
    const bet = parseFloat(document.getElementById('cards-bet').value);
    if (isNaN(bet) || bet < 10) return toast('Минимальная ставка: 10 ₽', 'lose');
    if (bet > balance) return toast('Недостаточно средств', 'lose');

    updateBalance(-bet);
    const winPrize = pickPrize();
    const items = [];

    for (let i = 0; i < 4; i++) {
        items.push({ prize: winPrize, isWin: true, fakePrize: pickFakePrize(winPrize.id) });
    }

    const counts = { [winPrize.id]: 4 };
    const others = PRIZES.filter(p => p.id !== winPrize.id);
    for (let i = 0; i < 12; i++) {
        let p, tries = 0;
        do {
            p = others[Math.floor(Math.random() * others.length)];
            tries++;
        } while ((counts[p.id] || 0) >= 2 && tries < 50);
        counts[p.id] = (counts[p.id] || 0) + 1;
        items.push({ prize: p, isWin: false, fakePrize: null });
    }

    for (let i = items.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [items[i], items[j]] = [items[j], items[i]];
    }

    cards = {
        active: true, items: items, opened: 0, matchCount: 0,
        winPrize: winPrize, bet: bet, busy: false, finished: false
    };
    renderCards();
    resetMatchBar();
    document.getElementById('cards-start').disabled = true;
    document.getElementById('cards-cashout').disabled = true;
    updateCardsInfo();
    soundClick();
}

function renderCards() {
    const grid = document.getElementById('cards-grid');
    grid.innerHTML = '';
    cards.items.forEach((item, i) => {
        const card = document.createElement('div');
        card.className = 'scratch-card';
        card.dataset.idx = i;
        card.innerHTML = `
            <div class="scratch-inner">
                <div class="scratch-back"></div>
                <div class="scratch-face">
                    <img src="${prizeImages[item.prize.id]}" alt="${item.prize.name}">
                    <div class="prize-label">${item.prize.name}</div>
                    <div class="prize-multi">×${item.prize.multi}</div>
                </div>
            </div>
        `;
        card.onclick = () => clickCard(i, card);
        grid.appendChild(card);
    });
}

function disableRemainingCards() {
    document.querySelectorAll('.scratch-card').forEach(c => {
        if (!c.classList.contains('flipped') && !c.classList.contains('fake-flip') && !c.classList.contains('transforming')) {
            c.classList.add('disabled');
        }
    });
}

function clickCard(idx, el) {
    if (!cards.active || cards.busy || cards.finished) return;
    if (el.classList.contains('flipped') || el.classList.contains('fake-flip') || el.classList.contains('transforming') || el.classList.contains('disabled')) return;

    const item = cards.items[idx];

    if (item.isWin) {
        if (cards.matchCount === 3) {
            cards.busy = true;
            cards.opened++;
            runFourthCardAnimation(el, item);
        } else {
            cards.busy = true;
            cards.opened++;
            cards.matchCount++;
            el.classList.add('flipped');
            soundFlip();
            fillMatchDot(cards.matchCount - 1);
            setTimeout(() => {
                el.classList.add('matched');
                cards.busy = false;
                beep(500 + cards.matchCount * 150, 0.1, 'sine', 0.08);
                updateCardsInfo();
            }, 700);
        }
    } else {
        cards.busy = true;
        cards.opened++;
        el.classList.add('flipped');
        soundFlip();
        setTimeout(() => {
            cards.busy = false;
            updateCardsInfo();
        }, 700);
    }
}

function runFourthCardAnimation(el, item) {
    const face = el.querySelector('.scratch-face');
    const img = face.querySelector('img');
    const label = face.querySelector('.prize-label');
    const multi = face.querySelector('.prize-multi');

    const fake = item.fakePrize;
    const real = item.prize;

    img.src = prizeImages[fake.id];
    label.textContent = fake.name;
    multi.textContent = '×' + fake.multi;

    el.classList.add('fake-flip');
    soundFake();

    setTimeout(() => {
        el.classList.add('fake-reveal');
        toast('Кажется, не то...', 'lose');
        soundLose();
    }, 1200);

    setTimeout(() => {
        img.src = prizeImages[real.id];
        label.textContent = real.name;
        multi.textContent = '×' + real.multi;
        el.classList.remove('fake-reveal');
        el.classList.add('transforming');
        soundTransform();
        toast('Подождите...', 'win');
    }, 2400);

    setTimeout(() => {
        el.classList.remove('transforming');
        el.classList.add('flipped', 'grand-win');
        soundGrandWin();
        launchConfetti(150);

        cards.matchCount = 4;
        cards.finished = true;
        cards.active = false;
        cards.busy = false;

        fillMatchDot(3);
        disableRemainingCards();

        setTimeout(() => {
            el.classList.remove('grand-win');
            el.classList.add('matched');
            document.getElementById('cards-cashout').disabled = false;
            updateCardsInfo();
            toast('ДЖЕКПОТ! 4 одинаковых! Забирайте ×' + real.multi, 'win');
        }, 1500);
    }, 3600);

    updateCardsInfo();
}

function updateCardsInfo() {
    document.getElementById('cards-match').textContent = cards.matchCount + ' / 4';
    document.getElementById('cards-opened').textContent = cards.opened + ' / 16';
    const potential = cards.matchCount === 4 && cards.winPrize ? cards.bet * cards.winPrize.multi : 0;
    document.getElementById('cards-profit').textContent = fmt(potential) + ' ₽';
}

function cashoutCards() {
    if (cards.matchCount < 4) return;
    const win = cards.bet * cards.winPrize.multi;
    updateBalance(win);
    updateStats(true, win - cards.bet);
    document.getElementById('cards-start').disabled = false;
    document.getElementById('cards-cashout').disabled = true;
    launchConfetti(60);
    toast('Получено: +' + fmt(win) + ' ₽ (×' + cards.winPrize.multi + ')', 'win');
    soundWin();
}

// ============ CRASH ============
const crash = {
    state: 'idle',
    multiplier: 1.00,
    crashPoint: 2.00,
    startTime: 0,
    betPlaced: false,
    betAmount: 0,
    cashedOut: false,
    cashoutMulti: 0,
    history: [],
    pathPoints: [],
    animFrame: null,
    countdownInterval: null,
    lastTickInt: 0
};

const crashCanvas = document.getElementById('crash-canvas');
const crashCtx = crashCanvas ? crashCanvas.getContext('2d') : null;
const crashMultiEl = document.getElementById('crash-multi');
const crashStatusBadge = document.getElementById('crash-status-badge');
const crashStatusText = document.getElementById('crash-status-text');

function resizeCrashCanvas() {
    if (!crashCanvas) return;
    const rect = crashCanvas.getBoundingClientRect();
    if (rect.width === 0 || rect.height === 0) return;
    const dpr = window.devicePixelRatio || 1;
    crashCanvas.width = Math.floor(rect.width * dpr);
    crashCanvas.height = Math.floor(rect.height * dpr);
    if (crashCtx) {
        crashCtx.setTransform(1, 0, 0, 1, 0, 0);
        crashCtx.scale(dpr, dpr);
    }
}

function generateCrashPoint() {
    const r = Math.random();
    if (r < 0.03) return 1.00;
    const cp = 0.97 / (1 - r);
    return Math.max(1.00, Math.min(cp, 100));
}

function setCrashState(state, text) {
    crash.state = state;
    crashStatusBadge.textContent = text;
    crashStatusBadge.className = 'crash-status ' + state;
    crashStatusText.textContent = text;
    crashMultiEl.className = 'crash-multi ' + state;
}

function drawCrashFrame() {
    if (!crashCtx || !crashCanvas) return;
    const rect = crashCanvas.getBoundingClientRect();
    if (rect.width === 0 || rect.height === 0) return;
    
    const w = rect.width;
    const h = rect.height;
    
    crashCtx.clearRect(0, 0, w, h);
    
    crashCtx.strokeStyle = 'rgba(42, 53, 80, 0.5)';
    crashCtx.lineWidth = 1;
    for (let i = 1; i < 5; i++) {
        const y = (h / 5) * i;
        crashCtx.beginPath();
        crashCtx.setLineDash([4, 4]);
        crashCtx.moveTo(0, y);
        crashCtx.lineTo(w, y);
        crashCtx.stroke();
    }
    crashCtx.setLineDash([]);
    
    if (crash.pathPoints.length > 1) {
        const pad = 30;
        const plotW = w - pad * 2;
        const plotH = h - pad * 2;
        
        const lastP = crash.pathPoints[crash.pathPoints.length - 1];
        const maxT = Math.max(lastP.t, 3);
        const maxM = Math.max(crash.multiplier * 1.25, 2);
        
        const gradient = crashCtx.createLinearGradient(0, h, 0, 0);
        if (crash.state === 'crashed') {
            gradient.addColorStop(0, 'rgba(234, 57, 67, 0)');
            gradient.addColorStop(1, 'rgba(234, 57, 67, 0.25)');
        } else {
            gradient.addColorStop(0, 'rgba(22, 199, 132, 0)');
            gradient.addColorStop(1, 'rgba(245, 197, 66, 0.25)');
        }
        
        crashCtx.beginPath();
        crashCtx.moveTo(pad, h - pad);
        for (const p of crash.pathPoints) {
            const x = pad + (p.t / maxT) * plotW;
            const y = h - pad - ((p.m - 1) / (maxM - 1)) * plotH;
            crashCtx.lineTo(x, y);
        }
        const lastX = pad + (lastP.t / maxT) * plotW;
        const lastY = h - pad - ((lastP.m - 1) / (maxM - 1)) * plotH;
        crashCtx.lineTo(lastX, h - pad);
        crashCtx.closePath();
        crashCtx.fillStyle = gradient;
        crashCtx.fill();
        
        crashCtx.beginPath();
        crashCtx.moveTo(pad, h - pad);
        for (const p of crash.pathPoints) {
            const x = pad + (p.t / maxT) * plotW;
            const y = h - pad - ((p.m - 1) / (maxM - 1)) * plotH;
            crashCtx.lineTo(x, y);
        }
        const lineColor = crash.state === 'crashed' ? '#ea3943' : '#f5c542';
        crashCtx.strokeStyle = lineColor;
        crashCtx.lineWidth = 3;
        crashCtx.shadowColor = lineColor;
        crashCtx.shadowBlur = 15;
        crashCtx.stroke();
        crashCtx.shadowBlur = 0;
        
        const emoji = crash.state === 'crashed' ? '💥' : '🚀';
        crashCtx.font = '32px Arial';
        crashCtx.textAlign = 'center';
        crashCtx.textBaseline = 'middle';
        crashCtx.fillText(emoji, lastX, lastY);
    }
}

function placeCrashBet() {
    if (crash.state === 'countdown' || crash.state === 'flying') {
        return toast('Раунд уже начался! Дождитесь окончания', 'lose');
    }
    
    const bet = parseFloat(document.getElementById('crash-bet').value);
    if (isNaN(bet) || bet < 10) return toast('Минимальная ставка: 10 ₽', 'lose');
    if (bet > balance) return toast('Недостаточно средств', 'lose');
    
    updateBalance(-bet);
    crash.betPlaced = true;
    crash.betAmount = bet;
    
    document.getElementById('crash-bet-display').textContent = fmt(bet) + ' ₽';
    document.getElementById('crash-bet-btn').disabled = true;
    
    toast('Ставка ' + fmt(bet) + ' ₽ принята. Ракета стартует!', 'win');
    soundClick();
    updateCrashUI();
    
    startCrashRound();
}

function startCrashRound() {
    if (crash.animFrame) cancelAnimationFrame(crash.animFrame);
    if (crash.countdownInterval) clearInterval(crash.countdownInterval);
    crash.animFrame = null;
    crash.countdownInterval = null;
    
    crash.crashPoint = generateCrashPoint();
    crash.multiplier = 1.00;
    crash.pathPoints = [];
    crash.cashedOut = false;
    crash.cashoutMulti = 0;
    crash.lastTickInt = 0;
    
    setCrashState('countdown', 'Обратный отсчёт');
    
    let countdown = 3;
    crashMultiEl.textContent = countdown;
    beep(400, 0.15, 'sine', 0.07);
    
    crash.countdownInterval = setInterval(() => {
        countdown--;
        if (countdown > 0) {
            crashMultiEl.textContent = countdown;
            beep(400 + (3 - countdown) * 150, 0.15, 'sine', 0.08);
        } else {
            clearInterval(crash.countdownInterval);
            crash.countdownInterval = null;
            launchCrash();
        }
    }, 1000);
}

function launchCrash() {
    setCrashState('flying', 'Полёт 🚀');
    crash.startTime = performance.now();
    crash.multiplier = 1.00;
    crash.pathPoints = [{ t: 0, m: 1.00 }];
    
    document.getElementById('crash-cashout-btn').disabled = false;
    
    beep(600, 0.1); setTimeout(() => beep(800, 0.1), 100); setTimeout(() => beep(1000, 0.15), 200);
    
    function tick() {
        if (crash.state !== 'flying') return;
        
        const elapsed = (performance.now() - crash.startTime) / 1000;
        crash.multiplier = Math.pow(1.06, elapsed * 10);
        
        if (crash.multiplier >= crash.crashPoint) {
            crash.multiplier = crash.crashPoint;
            crash.pathPoints.push({ t: elapsed, m: crash.crashPoint });
            crashRoundEnd();
            return;
        }
        
        if (crash.betPlaced && !crash.cashedOut) {
            const autoMulti = parseFloat(document.getElementById('crash-auto').value);
            if (!isNaN(autoMulti) && autoMulti >= 1.01 && crash.multiplier >= autoMulti) {
                cashoutCrash();
            }
        }
        
        crashMultiEl.textContent = crash.multiplier.toFixed(2) + '×';
        crash.pathPoints.push({ t: elapsed, m: crash.multiplier });
        
        if (crash.pathPoints.length > 300) {
            crash.pathPoints = crash.pathPoints.filter((_, i) => i % 2 === 0 || i === crash.pathPoints.length - 1);
        }
        
        updateCrashUI();
        drawCrashFrame();
        
        const currentTickInt = Math.floor(crash.multiplier * 2);
        if (currentTickInt !== crash.lastTickInt) {
            crash.lastTickInt = currentTickInt;
            beep(500 + Math.min(crash.multiplier * 80, 1500), 0.04, 'sine', 0.04);
        }
        
        crash.animFrame = requestAnimationFrame(tick);
    }
    
    crash.animFrame = requestAnimationFrame(tick);
}

function crashRoundEnd() {
    if (crash.animFrame) {
        cancelAnimationFrame(crash.animFrame);
        crash.animFrame = null;
    }
    
    setCrashState('crashed', 'Взорвалась 💥');
    crashMultiEl.textContent = crash.crashPoint.toFixed(2) + '×';
    
    drawCrashFrame();
    soundLose();
    
    if (crash.betPlaced && !crash.cashedOut) {
        updateStats(false, crash.betAmount);
        toast('💥 Ракета взорвалась на ' + crash.crashPoint.toFixed(2) + '×. -' + fmt(crash.betAmount) + ' ₽', 'lose');
    }
    
    crash.history.unshift(crash.crashPoint);
    if (crash.history.length > 15) crash.history.pop();
    renderCrashHistory();
    
    crash.betPlaced = false;
    crash.betAmount = 0;
    document.getElementById('crash-bet-display').textContent = '—';
    document.getElementById('crash-cashout-btn').disabled = true;
    updateCrashUI();
    
    setTimeout(() => {
        setCrashState('idle', 'Ожидание ставки');
        crashMultiEl.innerHTML = 'Нажми «Сделать ставку»<br>чтобы запустить ракету 🚀';
        document.getElementById('crash-bet-btn').disabled = false;
        crash.pathPoints = [];
        drawCrashFrame();
    }, 2500);
}

function cashoutCrash() {
    if (!crash.betPlaced || crash.cashedOut || crash.state !== 'flying') return;
    
    crash.cashedOut = true;
    crash.cashoutMulti = crash.multiplier;
    const win = crash.betAmount * crash.multiplier;
    
    updateBalance(win);
    updateStats(true, win - crash.betAmount);
    
    document.getElementById('crash-cashout-btn').disabled = true;
    toast('💰 Забрали на ' + crash.multiplier.toFixed(2) + '×! +' + fmt(win) + ' ₽', 'win');
    soundWin();
    launchConfetti(40);
    updateCrashUI();
}

function updateCrashUI() {
    let profit = 0;
    if (crash.betPlaced) {
        const multi = crash.cashedOut ? crash.cashoutMulti : crash.multiplier;
        profit = crash.betAmount * multi;
    }
    document.getElementById('crash-profit').textContent = fmt(profit) + ' ₽';
}

function renderCrashHistory() {
    const el = document.getElementById('crash-history');
    if (!el) return;
    el.innerHTML = crash.history.map(cp => {
        let cls = 'low';
        if (cp >= 2) cls = 'mid';
        if (cp >= 5) cls = 'high';
        return `<div class="crash-hist-item ${cls}">${cp.toFixed(2)}×</div>`;
    }).join('');
}

document.getElementById('crash-bet').addEventListener('input', updateCrashUI);

window.addEventListener('resize', () => {
    if (document.getElementById('view-crash').classList.contains('active')) {
        resizeCrashCanvas();
        drawCrashFrame();
    }
});

// ============ INIT ============
function initAll() {
    for (let i = 0; i < 8; i++) {
        crash.history.push(generateCrashPoint());
    }
    renderCrashHistory();
    
    setTimeout(() => {
        resizeCrashCanvas();
        drawCrashFrame();
        setCrashState('idle', 'Ожидание ставки');
    }, 300);
    
    buildRouletteWheel();
    buildBetTable();
    updateRouletteUI();
}

if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initAll);
} else {
    initAll();
}
</script>
</body>
</html>
