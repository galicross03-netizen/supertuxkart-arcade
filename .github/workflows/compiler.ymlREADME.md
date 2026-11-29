name: Compiler SuperTuxKart Arcade
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: windows-2022
    steps:
      - name: Reglage Git (fins de ligne)
        run: git config --global core.autocrlf false
      - name: Recuperer arcade.patch
        uses: actions/checkout@v4
        with:
          path: arcade
      - name: Telecharger SuperTuxKart 1.5 (code officiel)
        run: git clone --depth 1 --branch 1.5 https://github.com/supertuxkart/stk-code stk-code
      - name: Appliquer les modifications Arcade
        working-directory: stk-code
        run: git apply --whitespace=nowarn ../arcade/arcade.patch
      - name: Telecharger les bibliotheques Windows
        working-directory: stk-code
        shell: bash
        run: |
          curl -sSL -o deps.zip https://github.com/supertuxkart/dependencies/releases/download/preview/dependencies-win-x86_64.zip
          unzip -q deps.zip
      - name: Configurer
        working-directory: stk-code
        run: cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_SYSTEM_NAME=Windows -DCMAKE_SYSTEM_PROCESSOR=x86_64 -DCHECK_ASSETS=OFF
      - name: Compiler
        working-directory: stk-code
        run: cmake --build build --config Release -- /m
      - name: Envoyer le resultat
        uses: actions/upload-artifact@v4
        with:
          name: SuperTuxKart-Arcade-exe
          path: |
            stk-code/build/bin/**/*.exe
            stk-code/build/bin/**/*.dll
