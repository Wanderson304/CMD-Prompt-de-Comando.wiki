**Scrripts**

[Script de manutenção do Windows](https://github.com/felipewehcode/Suporte_TI/tree/main) <br> 

[[Validar se um texto ou caracter já existe dentro de um doc .txt]]

REM ## Aqui ativamos o UTF-8 <br>

REM change CHCP to UTF-8 <br>
CHCP 65001 <br>

REM ## Aqui desabilitamos o Echo <br>
@echo off <br>

REM ## aqui eu navego até a pasta Mesa. Eu naveguei aos poucos mas pode ser um unico comando <br>

D: <br>

cd "Bravo GRC\Gestão da TI - BRAVO GRC - Operacional"  <br>
cd  Mesa <br>


REM ## Aqui eu seto uma varivel com o texto que quero <br>

set texto= mamao <br>

REM ## Aqui eu limpo a tela <br>

cls <br>


REM Aqui eu executo minha condição <br>

findstr %texto% "hosts.txt" <br>

if NOT %ERRORLEVEL% EQU 1 (  <br>
  echo ja existe o texto %texto% no arquivo hosts.txt <br>
  echo O prompt será fechado em 10 segundo ou até você precionar uma tecla <br>
  set texto=  <br>
  timeout 10  <br>

cls  <br>
exit <br>

) else ( <br>
echo  "NÃO EXISTE o texto %texto% no arquivo hosts.txt" <br>

echo %texto% >> hosts.txt <br>

echo "Texto adicionado com sucesso <br>
echo O prompt será fechado em 10 segundo ou até você precionar uma tecla <br>
exit <br>

) <br>
