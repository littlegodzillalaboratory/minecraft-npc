---
title: BaseEngine
kind: class
longname: BaseEngine
description: Provide the shared lifecycle contract for continuously evaluated NPC engines. Concrete engines supply their identity, evaluation interval, and policy while this class owns scheduling, status, overlap prevention, and error handling.
---

# BaseEngine

<SourceLink href="/minecraft-npc/doc/jsdoc/source/engines/base-js/#L10" label="base.js:10" />

Provide the shared lifecycle contract for continuously evaluated NPC engines. Concrete engines supply their identity, evaluation interval, and policy while this class owns scheduling, status, overlap prevention, and error handling.

---

## Constructor

<Signature code="new BaseEngine(npc): BaseEngine" />

---

## Instance Methods

<MemberHeading id="getid" depth="3" name="getId" sig="getId()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/base-js/#L21" sourceLabel="base.js:21" />

Return the stable engine identifier implemented by a concrete engine.

<MemberHeading id="getevaluationintervalinseconds" depth="3" name="getEvaluationIntervalInSeconds" sig="getEvaluationIntervalInSeconds()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/base-js/#L26" sourceLabel="base.js:26" />

Return the concrete engine's evaluation interval in seconds.

<MemberHeading id="evaluate" depth="3" name="evaluate" sig="evaluate()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/base-js/#L33" sourceLabel="base.js:33" />

Evaluate concrete policy and return its current goal and outcome.

<MemberHeading id="start" depth="3" name="start" sig="start()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/base-js/#L38" sourceLabel="base.js:38" />

Enable the engine and immediately schedule its first evaluation.

<MemberHeading id="stop" depth="3" name="stop" sig="stop()" />

<MemberMeta badges="async" sourceHref="/minecraft-npc/doc/jsdoc/source/engines/base-js/#L47" sourceLabel="base.js:47" />

Disable the engine, cancel its timer, and stop autonomous movement.

<MemberHeading id="getstatus" depth="3" name="getStatus" sig="getStatus()" />

<MemberMeta sourceHref="/minecraft-npc/doc/jsdoc/source/engines/base-js/#L58" sourceLabel="base.js:58" />

Return display-ready lifecycle information without exposing internals.
