---
title: Homesteader
kind: class
longname: Homesteader
description: Continuously evaluates deterministic survival policy and delegates decisions to the same actions available to players. Higher-level autonomous planning can be added as another engine without changing the action or skill layers.
---

# Homesteader

<SourceLink href="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L32" label="homesteader.js:32" />

Continuously evaluates deterministic survival policy and delegates decisions to the same actions available to players. Higher-level autonomous planning can be added as another engine without changing the action or skill layers.

---

## Constructor

<Signature code="new Homesteader(npc, opts): Homesteader" />

---

## Instance Methods

<MemberHeading id="getid" depth="3" name="getId" sig="getId()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L58" sourceLabel="homesteader.js:58" />

Return the stable identifier used for this autonomous policy engine.

<MemberHeading id="getevaluationintervalinseconds" depth="3" name="getEvaluationIntervalInSeconds" sig="getEvaluationIntervalInSeconds()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L63" sourceLabel="homesteader.js:63" />

Return the configured delay between survival policy evaluations.

<MemberHeading id="evaluate" depth="3" name="evaluate" sig="evaluate()" />

<MemberMeta badges="async" sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L68" sourceLabel="homesteader.js:68" />

Observe survival state, select one policy decision, and execute it.

<MemberHeading id="isnight" depth="3" name="_isNight" sig="_isNight()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L166" sourceLabel="homesteader.js:166" />

Return whether Minecraft time is within the normal sleeping period.

<MemberHeading id="isathome" depth="3" name="_isAtHome" sig="_isAtHome()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L171" sourceLabel="homesteader.js:171" />

Return whether the observed position is within the configured home area.

<MemberHeading id="canretrysleep" depth="3" name="_canRetrySleep" sig="_canRetrySleep()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L181" sourceLabel="homesteader.js:181" />

Return whether enough time has passed since the previous sleep attempt.
