---
title: 小游戏
date: 2026-12-13 14:50:00
type: page
description: 目前只有一个能玩的小游戏（2048），是 vibe coding 出来的，其余游戏等学好之后再陆续上架。
---

目前只有一个能玩的小游戏，是 vibe coding 出来的。剩下几个等我学明白了，再一个个搬上来。

<div class="game-list">
  <a class="game-card" href="/games/2048.html">
    <span class="game-icon">🎮</span>
    <span class="game-text">
      <span class="game-title">2048</span>
      <span class="game-desc">点开即玩 · 键盘或滑动都能玩</span>
    </span>
  </a>
</div>

<style>
.game-list {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin: 22px 0 6px;
}
.game-card {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  min-width: 260px;
  padding: 18px 24px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.10);
  border: 1px solid rgba(255, 255, 255, 0.20);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  text-decoration: none !important;
  transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease;
}
.game-card:hover {
  background: rgba(255, 255, 255, 0.20);
  border-color: var(--btn-bg, #49b1f5);
  transform: translateY(-3px);
}
.game-icon {
  font-size: 28px;
  line-height: 1;
}
.game-text {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.game-title {
  font-size: 19px;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: 0.5px;
}
.game-desc {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.72);
}
/* 手机竖屏：卡片撑满一列 */
@media (max-width: 768px) {
  .game-list { display: block; }
  .game-card { width: 100%; min-width: 0; }
}
</style>
