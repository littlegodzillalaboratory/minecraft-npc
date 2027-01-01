REPO_ROOT := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/../..)
COMPOSE = docker compose -f $(REPO_ROOT)/test-integration/fixtures/docker-compose.yaml

install-minecraft-npc:
	cd $(REPO_ROOT) && \
		npm install && \
		npm link . && \
		npm link minecraft-npc

# Wait for the server image's health check, so that the bot can connect straight away
start-minecraft-server:
	$(COMPOSE) up --detach --wait --wait-timeout 300

stop-minecraft-server:
	$(COMPOSE) down --volumes

# The NPC keeps running once spawned, so stop it after it has spawned, or after 60 seconds.
# The API keys are placeholders, the ChatGPT plugin only requires them to be set.
run-bot:
	@mkdir -p $(REPO_ROOT)/stage
	@log=$(REPO_ROOT)/stage/minecraft-npc.log; \
	CHATGPT_MESSAGE_API_KEY=sk-someapikey1 CHATGPT_MODERATION_API_KEY=sk-someapikey2 \
		$(REPO_ROOT)/node_modules/.bin/minecraft-npc start --conf-file $(REPO_ROOT)/examples/minecraft-npc.yaml > $$log 2>&1 & \
	pid=$$!; \
	for i in $$(seq 60); do \
		sleep 1; \
		if grep -q 'has been spawned' $$log || ! kill -0 $$pid 2>/dev/null; then break; fi; \
	done; \
	kill $$pid 2>/dev/null; \
	cat $$log; \
	grep -q 'has been spawned' $$log

.PHONY: install-minecraft-npc start-minecraft-server stop-minecraft-server run-bot
