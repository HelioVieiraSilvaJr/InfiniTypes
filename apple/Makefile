APP_NAME    := InfiniTypes
DERIVED     := build/DerivedData
APP         := $(DERIVED)/Build/Products/Debug/$(APP_NAME).app
RELEASE_APP := $(DERIVED)/Build/Products/Release/$(APP_NAME).app
VERSION     := $(shell sed -nE 's/^ *MARKETING_VERSION: "(.*)"/\1/p' project.yml)
# O nome que o tap do Homebrew procura em cada Release
DMG         := dist/$(APP_NAME)-macos-$(VERSION).dmg

# Time da Apple, lido de Config/Signing.local.xcconfig (só para make notarize)
TEAM_ID        := $(shell sed -nE 's/^ *DEVELOPMENT_TEAM *= *([A-Z0-9]+).*/\1/p' Config/Signing.local.xcconfig 2>/dev/null)
# Perfil criado com `xcrun notarytool store-credentials` (ver ../docs/DISTRIBUICAO.md)
NOTARY_PROFILE ?= InfiniTypes
# Como o notarytool se identifica. A CI troca o perfil pela chave da API, que vem dos segredos do repositório.
NOTARY_AUTH    ?= --keychain-profile $(NOTARY_PROFILE)
DEVELOPER_ID    = $(shell security find-identity -v -p codesigning | grep "Developer ID Application" | grep "($(TEAM_ID))" | head -1 | awk '{print $$2}')

.PHONY: project build test run install ios ios-run ios-device release dmg package notarize clean

# Gera o .xcodeproj a partir do project.yml
project:
	xcodegen generate --quiet

build: project
	xcodebuild -project $(APP_NAME).xcodeproj -scheme $(APP_NAME) -configuration Debug \
		-destination 'platform=macOS,arch=arm64' -derivedDataPath $(DERIVED) -quiet build

test: project
	xcodebuild -project $(APP_NAME).xcodeproj -scheme $(APP_NAME) -configuration Debug \
		-destination 'platform=macOS,arch=arm64' -derivedDataPath $(DERIVED) -quiet test

# Encerra a instância anterior e abre o build novo (caminho fixo, para o macOS manter as permissões)
run: build
	-pkill -x $(APP_NAME)
	@while pgrep -x $(APP_NAME) >/dev/null; do sleep 0.2; done
	@sleep 0.5 # o LaunchServices demora um pouco para registrar o encerramento
	open $(APP)

# Instala o build de Release em /Applications, para o uso do dia a dia. Os builds de desenvolvimento
# continuam na pasta build/ e não substituem o app aberto (o que faria o macOS negar as permissões).
INSTALL_DIR ?= /Applications

install: release
	-pkill -x $(APP_NAME)
	@while pgrep -x $(APP_NAME) >/dev/null; do sleep 0.2; done
	rm -rf "$(INSTALL_DIR)/$(APP_NAME).app"
	ditto $(RELEASE_APP) "$(INSTALL_DIR)/$(APP_NAME).app"
	@sleep 0.5
	open "$(INSTALL_DIR)/$(APP_NAME).app"

# App do iPhone, para o simulador (no aparelho, abra o projeto no Xcode com o seu time)
IOS_SIM ?= iPhone 17
IOS_APP := $(DERIVED)/Build/Products/Debug-iphonesimulator/$(APP_NAME).app

ios: project
	xcodebuild -project $(APP_NAME).xcodeproj -scheme $(APP_NAME)iOS -configuration Debug \
		-destination 'generic/platform=iOS Simulator' -derivedDataPath $(DERIVED) -quiet build

ios-run: ios
	-xcrun simctl boot "$(IOS_SIM)"
	open -a Simulator
	xcrun simctl install "$(IOS_SIM)" $(IOS_APP)
	xcrun simctl launch "$(IOS_SIM)" com.infinidim.InfiniTypes

# App do iPhone num aparelho pareado com este Mac (cabo ou Wi-Fi), com o Modo de Desenvolvedor ligado.
# Assina com o time de Config/Signing.local.xcconfig; o Xcode registra o aparelho e cria os perfis.
# IOS_DEVICE é o nome do aparelho, como aparece em `xcrun devicectl list devices`.
IOS_DEVICE ?=
IOS_DEVICE_APP := $(DERIVED)/Build/Products/Release-iphoneos/$(APP_NAME).app

ios-device: project
	@test -n "$(TEAM_ID)" || { echo "Falta o DEVELOPMENT_TEAM em Config/Signing.local.xcconfig (ver ../CONTRIBUTING.md)."; exit 1; }
	@test -n "$(IOS_DEVICE)" || { echo 'Informe o aparelho: make ios-device IOS_DEVICE="Nome do iPhone" (lista: xcrun devicectl list devices)'; exit 1; }
	xcodebuild -project $(APP_NAME).xcodeproj -scheme $(APP_NAME)iOS -configuration Release \
		-destination 'platform=iOS,name=$(IOS_DEVICE)' -derivedDataPath $(DERIVED) -allowProvisioningUpdates \
		CODE_SIGN_STYLE=Automatic DEVELOPMENT_TEAM=$(TEAM_ID) CODE_SIGN_IDENTITY="Apple Development" -quiet build
	xcrun devicectl device install app --device "$(IOS_DEVICE)" $(IOS_DEVICE_APP)
	xcrun devicectl device process launch --device "$(IOS_DEVICE)" com.infinidim.InfiniTypes

release: project
	xcodebuild -project $(APP_NAME).xcodeproj -scheme $(APP_NAME) -configuration Release \
		-destination 'platform=macOS,arch=arm64' -derivedDataPath $(DERIVED) -quiet build

# Imagem de disco para instalar em outro Mac: abrir e arrastar o app para Aplicativos.
# Assinada como em Config/Signing.xcconfig: no outro Mac, o primeiro uso pede "Abrir Mesmo Assim".
dmg: release package

package:
	rm -rf build/dmg && mkdir -p build/dmg dist
	ditto $(RELEASE_APP) build/dmg/$(APP_NAME).app
	ln -s /Applications build/dmg/Applications
	hdiutil create -volname "$(APP_NAME) $(VERSION)" -srcfolder build/dmg -ov -format UDZO -quiet $(DMG)
	@echo "Gerado: $(DMG)"

# Versão para distribuir: assinada com Developer ID, notarizada pela Apple e com o ticket grampeado
# (staple) no .dmg, para abrir em qualquer Mac sem liberação manual.
notarize: project
	@test -n "$(TEAM_ID)" || { echo "Falta o DEVELOPMENT_TEAM em Config/Signing.local.xcconfig (ver ../docs/DISTRIBUICAO.md)."; exit 1; }
	@test -n "$(DEVELOPER_ID)" || { echo "Falta o certificado \"Developer ID Application\" do time $(TEAM_ID) no Keychain (ver ../docs/DISTRIBUICAO.md)."; exit 1; }
	@xcrun notarytool history $(NOTARY_AUTH) >/dev/null || { echo "A Apple não aceitou a credencial de notarização (perfil \"$(NOTARY_PROFILE)\"; ver ../docs/DISTRIBUICAO.md)."; exit 1; }
	xcodebuild -project $(APP_NAME).xcodeproj -scheme $(APP_NAME) -configuration Release \
		-destination 'platform=macOS,arch=arm64' -derivedDataPath $(DERIVED) \
		CODE_SIGN_IDENTITY="Developer ID Application" OTHER_CODE_SIGN_FLAGS=--timestamp -quiet build
	codesign --verify --strict $(RELEASE_APP)
	$(MAKE) package
	codesign --sign "$(DEVELOPER_ID)" --timestamp $(DMG)
	xcrun notarytool submit $(DMG) $(NOTARY_AUTH) --wait
	xcrun stapler staple $(DMG)
	spctl --assess --type open --context context:primary-signature -vv $(DMG)
	@echo "Notarizado: $(DMG)"

clean:
	rm -rf build dist $(APP_NAME).xcodeproj
