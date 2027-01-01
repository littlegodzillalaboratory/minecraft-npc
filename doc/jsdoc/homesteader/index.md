---
title: Homesteader
kind: class
longname: Homesteader
description: Continuously evaluates deterministic survival policy and delegates decisions to the same actions available to players. Higher-level autonomous planning can be added as another engine without changing the action or skill layers.
---

# Homesteader

<SourceLink href="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L44" label="homesteader.js:44" />

Continuously evaluates deterministic survival policy and delegates decisions to the same actions available to players. Higher-level autonomous planning can be added as another engine without changing the action or skill layers.

---

## Constructor

<Signature code="new Homesteader(npc, opts): Homesteader" />

---

## Instance Methods

<MemberHeading id="getid" depth="3" name="getId" sig="getId()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L55" sourceLabel="homesteader.js:55" />

Return the stable identifier used for this autonomous policy engine.

<MemberHeading id="getevaluationintervalinseconds" depth="3" name="getEvaluationIntervalInSeconds" sig="getEvaluationIntervalInSeconds()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L60" sourceLabel="homesteader.js:60" />

Return the configured delay between survival policy evaluations.

<MemberHeading id="evaluate" depth="3" name="evaluate" sig="evaluate()" />

<MemberMeta badges="async" sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L65" sourceLabel="homesteader.js:65" />

Observe survival state, select one policy decision, and execute it.

<MemberHeading id="selectdecision" depth="3" name="_selectDecision" sig="_selectDecision()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L79" sourceLabel="homesteader.js:79" />

Select the first decision from the survival rules, in priority order.

<MemberHeading id="decideflee" depth="3" name="_decideFlee" sig="_decideFlee()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L96" sourceLabel="homesteader.js:96" />

Flee from the nearest threat when health is low.

<MemberHeading id="decidedefend" depth="3" name="_decideDefend" sig="_decideDefend()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L110" sourceLabel="homesteader.js:110" />

Attack the nearest threat.

<MemberHeading id="decideeat" depth="3" name="_decideEat" sig="_decideEat()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L128" sourceLabel="homesteader.js:128" />

Eat when hungry and food is available.

<MemberHeading id="decidenight" depth="3" name="_decideNight" sig="_decideNight()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L141" sourceLabel="homesteader.js:141" />

At night, go home, then sleep, waiting between sleep attempts.

<MemberHeading id="decidehunt" depth="3" name="_decideHunt" sig="_decideHunt()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L165" sourceLabel="homesteader.js:165" />

Hunt an allowed animal when food reserves are low.

<MemberHeading id="isnight" depth="3" name="_isNight" sig="_isNight()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L186" sourceLabel="homesteader.js:186" />

Return whether Minecraft time is within the normal sleeping period.

<MemberHeading id="isathome" depth="3" name="_isAtHome" sig="_isAtHome()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L191" sourceLabel="homesteader.js:191" />

Return whether the observed position is within the configured home area.

<MemberHeading id="canretrysleep" depth="3" name="_canRetrySleep" sig="_canRetrySleep()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/homesteader-js/#L201" sourceLabel="homesteader.js:201" />

Return whether enough time has passed since the previous sleep attempt.
