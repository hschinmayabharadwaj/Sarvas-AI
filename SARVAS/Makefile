# SARVAS: Go agent + FastAPI backend + React web page.
CONFIG ?= config.json
PY := services/auth/.venv/bin/python

# Runtime commands need local settings; builds and tests must not inherit .env.
ifneq ($(filter run run-service run-web up,$(MAKECMDGOALS)),)
-include .env
export
endif

.PHONY: install build build-agent build-web test test-agent test-api test-web lint run run-service run-web sandbox-image setup check up down clean

install:
	uv venv --allow-existing --python 3.12 services/auth/.venv
	uv pip install --python $(PY) -r services/auth/requirements-dev.txt
	cd services/ui && npm ci --no-audit --no-fund

build: build-agent build-web

build-agent:
	cd services/sandbox && CGO_ENABLED=0 go build -trimpath -o bin/ ./cmd/...

build-web:
	cd services/ui && npm run build

test: test-agent test-api test-web

test-agent:
	cd services/sandbox && go vet ./... && go test ./...

test-api:
	cd services/auth && .venv/bin/python -m pytest -q tests

test-web:
	cd services/ui && node --test src/routes.test.mjs src/lib/help.test.mjs
	cd services/ui && npm run build

lint:
	cd services/sandbox && test -z "$$(gofmt -l .)" && go vet ./...
	cd services/auth && .venv/bin/python -m ruff check . ../../scripts && .venv/bin/python -m mypy

# --- Docker Compose (self-hosting)
setup:
	python3 scripts/setup.py

check:
	python3 scripts/setup.py --check

up:
	docker compose $(if $(filter ollama,$(AI_PROVIDER)),--profile local-ai) up -d --build

down:
	docker compose --profile local-ai down

sandbox-image:
	docker build -f services/sandbox/image/Dockerfile -t sarvas-sandbox:latest .

run-service: build-agent
	./services/sandbox/bin/agent-service -config $(CONFIG)

run-web:
	cd services/auth && .venv/bin/python -m sarvas_web $(abspath $(CONFIG))

# Runs both; Ctrl-C stops both.
run: build
	@trap 'kill 0' INT TERM; \
	./services/sandbox/bin/agent-service -config $(CONFIG) & \
	(cd services/auth && .venv/bin/python -m sarvas_web $(abspath $(CONFIG))) & \
	wait

clean:
	rm -rf services/sandbox/bin services/ui/dist services/ui/dist-ssr
