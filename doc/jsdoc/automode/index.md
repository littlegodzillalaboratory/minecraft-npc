---
title: AutoMode
kind: class
longname: AutoMode
description: Coordinate the NPC's autonomous operating mode without implementing an autonomous policy itself. AutoMode owns the registry and selection of policy engines, ensures that only one engine is active, delegates lifecycle and status operations to that engine, and stops the current engine when changing policies. Keeping this orchestration separate lets callers enable or disable auto-mode through one stable API while future character policies can be introduced as additional BaseEngine implementations.
---

# AutoMode

<SourceLink href="/minecraft-npc/doc/jsdoc/source/auto-mode-js/#L15" label="auto-mode.js:15" />

Coordinate the NPC's autonomous operating mode without implementing an autonomous policy itself. AutoMode owns the registry and selection of policy engines, ensures that only one engine is active, delegates lifecycle and status operations to that engine, and stops the current engine when changing policies. Keeping this orchestration separate lets callers enable or disable auto-mode through one stable API while future character policies can be introduced as additional BaseEngine implementations.

---

## Constructor

<Signature code="new AutoMode(npc, opts): AutoMode" />

---

## Instance Methods

<MemberHeading id="enable" depth="3" name="enable" sig="enable()" />

<MemberMeta badges="async" sourceHref="/minecraft-npc/doc/jsdoc/source/auto-mode-js/#L23" sourceLabel="auto-mode.js:23" />

Enable auto-mode using the requested registered policy engine.

<MemberHeading id="disable" depth="3" name="disable" sig="disable()" />

<MemberMeta badges="async" sourceHref="/minecraft-npc/doc/jsdoc/source/auto-mode-js/#L39" sourceLabel="auto-mode.js:39" />

Disable the selected policy engine and its autonomous activity.

<MemberHeading id="getstatus" depth="3" name="getStatus" sig="getStatus()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/auto-mode-js/#L45" sourceLabel="auto-mode.js:45" />

Return mode state together with the selected policy engine identity.
