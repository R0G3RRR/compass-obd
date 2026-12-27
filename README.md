<p align="center">
  <img src="assets/logo.png" alt="Compass OBD Logo" width="140" />
</p>

<h1 align="center">Compass OBD</h1>

<p align="center">
  <strong>Aplicativo Android de telemetria em tempo real, diagnóstico de falhas, histórico de viagens e manutenção preventiva via OBD-II.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Plataforma-Android%20(APK%20Universal)-22C55E?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Vers%C3%A3o-v1.0.6-F59E0B?style=for-the-badge" alt="Versão v1.0.6" />
  <img src="https://img.shields.io/badge/Protocolo-OBD--II%20%2F%20UDS%20CAN-38BDF8?style=for-the-badge" alt="OBD-II / UDS" />
</p>

<p align="center">
  <a href="https://github.com/R0G3RRR/compass-obd/releases/latest/download/compass_obd.apk">
    <img src="https://img.shields.io/badge/BAIXAR%20APK%20(compass__obd.apk)-F59E0B?style=for-the-badge&logo=download&logoColor=0B0F14" alt="Baixar APK" />
  </a>
  <a href="https://r0g3rrr.github.io/compass-obd-web/">
    <img src="assets/compass-web.svg" alt="Abrir Compass OBD Web" />
  </a>
</p>

<p align="center">
  <a href="https://r0g3rrr.github.io/compass-obd-web/"><strong>Acessar a versão web</strong></a><br/>
  No Chrome, experimente a demonstração sem instalar o APK ou conecte um ELM327 compatível para consultar falhas em modo somente leitura.
</p>

---

## Sobre o aplicativo

O **Compass OBD** foi desenvolvido para oferecer uma interface limpa, escura (otimizada para uso no painel do veículo de dia e à noite) e com **linguagem acessível** para acompanhar a saúde do veículo no trânsito, registrar erros automaticamente no celular, salvar relatórios de viagem e auxiliar nas rotinas de manutenção preventiva via adaptador **OBD-II Bluetooth (ELM327)**.

> **Interface amigável:** cada grupo de informações possui um ícone de informação `(i)` explicando em linguagem simples o que o indicador significa, qual é a faixa normal de operação e quando ficar atento.

---

## Capturas de tela

<p align="center">
  <img src="assets/screenshots/painel.png" alt="Painel ao Vivo" width="185" />
  <img src="assets/screenshots/grafico.png" alt="Gráficos ao Vivo e DPF" width="185" />
  <img src="assets/screenshots/erros.png" alt="Diagnóstico e Limpeza de Erros" width="185" />
  <img src="assets/screenshots/viagens.png" alt="Relatórios de Viagem" width="185" />
  <img src="assets/screenshots/manutencao.png" alt="Manutenção, DPF e Bicos" width="185" />
</p>

---

## Principais funcionalidades

### 1. Painel ao Vivo (Telemetria)
- **Condução ao Vivo:** velocidade real (km/h) e rotação do motor (RPM) em destaque, com manutenção automática de tela ligada enquanto conectado.
- **Saúde do Carro:**
  - Temperatura do motor (líquido de arrefecimento) com alerta automático de superaquecimento (`>= 102 °C`).
  - Tensão da bateria e alternador com alerta de tensão baixa (`< 11,8 V`).
  - Pressão relativa do turbo (*boost* em bar).
  - Nível digital de combustível no tanque (%).
- **Gráficos ao Vivo:** curva em tempo real das últimas 60 leituras para Turbo, RPM, Temperatura do Motor, Temperatura do DPF, Bateria e Pressão Rail (com valores mínimo, atual e máximo).
- **Injeção & Ar do Motor:** pressão da linha de combustível (Common Rail em bar), esforço/carga do motor (%), temperatura do ar de admissão (°C) e fluxo de ar (sensor MAF em g/s).
- **Detecção automática Diesel / Flex (`PID 0151`):**
  - **Motores Diesel:** exibe temperatura do filtro DPF (`017C`), temperatura dos gases de escape (EGT `0178`), pressão diferencial DPF (`017A`), abertura/erro da válvula EGR (`012C/2D`) e **alerta automático de regeneração do DPF**.
  - **Motores Flex / Gasolina:** adapta automaticamente o painel e os gráficos exibindo ajuste de mistura curto e longo prazo (**STFT `0106` / LTFT `0107`**), avanço de ignição (`010E`) e posição da borboleta (`0111`).
- **Pedal & Diagnóstico:** sensores duplos do pedal do acelerador (D / E) e distância percorrida desde a última limpeza de falhas (km).

### 2. Erros (Diagnóstico, Limpeza Segura & Base Offline)
- **Sincronização automática ao conectar:** assim que o carro conecta (ou a ignição desperta), o app busca automaticamente erros multi-módulo, Freeze Frame, dados de manutenção com o carro parado e correção dos bicos injetores quando o motor entra em movimento.
- **Monitoramento contínuo em movimento:** checagem periódica somente leitura de códigos confirmados e pendentes.
- **Varredura multi-módulo sob demanda:** leitura de falhas via OBD-II padrão e UDS (Motor, Câmbio, Painel, Carroceria, além de consulta estendida a ABS/ESC, Direção EPS, 4x4/AWD e Clima) com **agrupamento inteligente** de códigos da mesma descrição.
- **Freeze Frame (Foto do Momento do Erro):** leitura via OBD-II Modo `02` mostrando velocidade, giro (RPM), temperatura, carga e pressão no instante em que a última falha ocorreu.
- **Limpeza de erros memorizados** limitada ao motor e ao painel identificados, com o carro parado, motor desligado, tensão verificada e nova leitura das falhas.
- **Histórico salvo localmente no celular:** os erros detectados (com data e hora) e eventuais falhas de conexão permanecem salvos no aparelho mesmo após fechar e reabrir o app.
- **Guia de solução e peças offline:** ao tocar em qualquer código de erro — ou digitá-lo no campo **Consultar Código de Erro** — o aplicativo exibe:
  - Explicação simples do problema;
  - Interpretação do subtipo elétrico (ex.: curto-circuito, circuito aberto/desconectado, mensagem ausente);
  - Passo a passo de verificação;
  - Peça relacionada, códigos OEM/equivalentes limpos para cópia individual e botão de pesquisa direta no Google (sempre confirme a aplicação exata pelo chassi/VIN antes da compra).

### 3. Viagens (Relatório Completo em Tela Cheia & Histórico)
- **Gravação automática ou manual:** inicia automaticamente quando o veículo entra em movimento (ou pelo botão manual) e salva o relatório completo no banco de dados local ao finalizar ou desconectar.
- **Painel detalhado em tela cheia:** ao tocar em qualquer viagem, abre um relatório completo com todas as médias, mínimas e máximas da condução:
  - Distância (km), duração, velocidade média/máxima, giro médio/máximo (RPM), carga do motor e pedal máximo;
  - Temperatura média/máxima do motor e admissão, pressão média/máxima do turbo (bar), fluxo MAF (g/s) e tensão média/mínima da bateria;
  - **Diesel:** alerta visual se houve regeneração do DPF na viagem, obstrução do DPF início → fim (%), temperatura média/máxima do DPF, EGT máximo, pressão diferencial máxima, EGR média e pressão Rail média/máxima;
  - **Flex / Gasolina:** médias de STFT, LTFT, avanço de ignição e abertura máxima da borboleta;
  - Combustível início → fim (e variação %) + botão para copiar o relatório completo ou excluir a viagem.

### 4. Manutenção Preventiva (com travas de segurança)

**Perfis de veículo** — Use **Coletar perfil do veículo** com o veículo estacionado para registrar os dados técnicos do motor e do painel. O perfil informado manualmente serve apenas para o relatório. As leituras específicas de manutenção e os comandos abaixo exigem o conjunto de centrais reconhecido do Compass MP 2.0 Multijet diesel. Outros conjuntos permanecem em modo somente leitura.

- **Saúde do Filtro DPF, Bicos Injetores & Vida Útil do Óleo (Diesel):** leitura direta via UDS da obstrução do filtro DPF (`%`), status da regeneração, **distância desde a última regeneração (km)**, **média entre regenerações (km)**, equilíbrio dos **4 bicos injetores (`mm³/i`)** com avaliação automática em linguagem simples e percentual de **vida útil restante do óleo** (`100%` -> `0%`).
- **Vistoria & Saúde Geral:** leitura do **odômetro real na central do motor (ECM)**, consumo medido (`l/h`), pressão Rail e turbo desejados, chassi eletrônico (VIN), status da luz de injeção (MIL), prontidão de emissões (*Readiness Monitors*) e códigos de peça originais das centrais eletrônicas com cópia rápida.
- Leitura dos contadores de manutenção do painel (distância restante, serviços restantes e referência) e do indicador de troca de óleo do motor.
- Rotinas protegidas por **travas automáticas de segurança** (`0 km/h`, `0 RPM`, bateria entre `11,5 V` e `14,8 V` e confirmação explícita):
  - Reset de aviso de revisão no painel do perfil validado;
  - Reset de troca de óleo do motor Diesel;
  - Sangria / escorva da bomba elétrica de diesel (5s) após troca do filtro de combustível;
  - Testes ativos de **Ventoinha 1 (baixa)** e **Ventoinha 2 (alta)** do radiador pela ECM.

### 5. Conexão Inteligente, Segundo Plano, Tela de Bloqueio & Atualização Automática
- **Bluetooth Classic (SPP) com Gatilho por Multimídia:** compatível com adaptadores ELM327 Bluetooth pareados no Android. Permite escolher **qualquer multimídia do carro** (original Uconnect, Pioneer, Android aftermarket, CarPlay/Android Auto box, etc.) como gatilho para conectar automaticamente no ELM327 ao entrar no veículo — sem tentativas repetidas em segundo plano e ignorando fones ou relógios.
- **Desconexão automática inteligente:** detecta automaticamente carro desligado (CAN em repouso ou queda do adaptador), salva a viagem em andamento e encerra o serviço em segundo plano para consumo zero de bateria.
- **Destaque visual claro para erros:** painel e manutenção preservam as cores originais do tema para leitura rápida e destacam automaticamente em **vermelho** (nome e valor) apenas quando há condição crítica ou erro real.
- **Atualização automática integrada:** verifica novas versões diretamente nas Releases oficiais do GitHub, baixa o APK com barra de progresso e abre o instalador nativo do Android.
- **Notificação rica na tela de bloqueio:** exibe telemetria ao vivo (`km/h`, `RPM`, motor, turbo, bateria, DPF/Flex, distância da viagem e erros) direto na tela de bloqueio (`VISIBILITY_PUBLIC`), com botões rápidos **Abrir** e **Desconectar**.
- **Widget Android (Tela Inicial e Tela de Bloqueio):** widget escuro nativo (`home_screen|keyguard`) com velocidade, RPM, temperatura do motor, bateria, status DPF/Turbo, viagem e contador de erros — atualizado passivamente (`updatePeriodMillis=0`, zero consumo quando offline).
- **Alertas críticos na tela de bloqueio:** notificações de alta prioridade para superaquecimento (`>= 102 °C`), bateria baixa (`< 11,8 V`), regeneração do DPF e novos códigos de erro.
- **Otimização de bateria:** polling adaptativo (`1,2 s` em 1º plano → `3 s` em 2º plano andando → `6 s` parado → `12 s` com ignição desligada), corte de ~65% do tráfego Bluetooth em 2º plano, suspensão de redesenho de UI/gráficos com tela apagada, liberação automática de tela/`WakeLock` em repouso e reconhecimento imediato da permissão de bateria do Android.
- **Console de Logs persistente:** registro das comunicações com filtro *Só erros* e cópia rápida para a área de transferência.

---

## Requisitos

- **Sistema:** Android 8.0 ou superior (APK universal otimizado para `arm64-v8a`, `armeabi-v7a` e `x86_64`).
- **Adaptador OBD-II:** interface ELM327 Bluetooth (SPP) (para uso contínuo no dia a dia, recomenda-se adaptadores de boa qualidade com recurso *auto-sleep* para evitar consumo de bateria com o carro desligado).

---

## Como instalar o APK

1. Baixe o arquivo **`compass_obd.apk`** na página de [**Releases**](https://github.com/R0G3RRR/compass-obd/releases/latest) (ou clique no botão **Baixar APK** no topo desta página).
2. Abra o arquivo baixado no celular Android.
3. Caso o Android solicite, autorize a instalação de aplicativos desta fonte (*Instalar apps desconhecidos*).
4. Conclua a instalação e abra o **Compass OBD**.
5. No primeiro uso via Bluetooth, pareie seu adaptador OBD-II nas configurações do Android, abra a aba **Conexão**, toque em **Buscar Aparelhos Bluetooth** e aceite a permissão de dispositivos próximos.

### Verificação de integridade (`v1.0.6`)

```text
Arquivo: compass_obd.apk
SHA-256: A85B74D61BEEB5EE9B8F32C1BCF1DAF315B02F3C4A88738B99315F4327A35AFC
```

---

## Changelog

### `v1.0.6`
- Corrigido um fechamento inesperado ao iniciar o monitoramento em segundo plano sem as permissões exigidas pelo Android.
- Se o Android negar a inicialização do serviço, o app encerra a tentativa e mantém a interface disponível.
- Versão pública sem o simulador LAB.

### `v1.0.5`
- Identificação automática do motor e do painel. As rotinas de manutenção exigem a combinação de centrais cadastrada para o Compass MP 2.0 Multijet diesel.
- Centrais desconhecidas ou com identificação incompleta ficam em modo somente leitura. A limpeza de falhas fica restrita ao motor e ao painel reconhecidos.
- Em **Manutenção → Coletar perfil do veículo**, escolha modelo, motor e ano para gerar um JSON local. A opção **Copiar JSON** inclui identificadores técnicos e PIDs disponíveis, sem VIN ou endereço Bluetooth.
- O catálogo inclui Compass, Commander e Renegade. A seleção manual serve para documentar a coleta e não habilita comandos. A comunicação depende do protocolo e das centrais do veículo.

A versão foi verificada em testes automatizados e simulação. Ainda falta a validação desta atualização em veículo real.

### `v1.0.4`
- **Catálogo de peças e busca aprimorados:** códigos OEM e equivalentes de mercado (Bosch, Pierburg, TSA, DS, Moura, Heliar) agora são listados e copiados individualmente, sem parênteses ou textos extras que atrapalhavam a pesquisa.
- **Pesquisa direta no Google:** adicionado termo comercial pronto por peça com botão de cópia rápida e botão **Pesquisar no Google** direto no guia de erros.

### `v1.0.3`
- **Ajuste visual de cores:** restaurado o tema colorido original no Painel e na aba Manutenção (velocidade em ciano, RPM/turbo/revisão em âmbar, bateria/tanque/óleo/bicos saudáveis em verde), mantendo o destaque em **vermelho** no nome e no valor exclusivamente quando houver erro ou condição crítica.

### `v1.0.2`
- **Bicos Injetores (Diesel EDC17C69):** leitura real validada dos 4 cilindros em `mm³/i` com resumo em linguagem simples (Normal ≤ `1,50`, Atenção `1,51–2,50`, Investigar > `2,50`).
- **Novas leituras ECM (Diesel):** distância desde a última regeneração do DPF (`km`), média entre regenerações (`km`), odômetro real da central do motor (`km`), consumo medido (`l/h`), pressão Rail desejada (`bar`) e pressão do turbo desejada (`mbar`).
- **Testes ativos de radiador (Diesel):** acionamento seguro de **Ventoinha 1 (baixa)** e **Ventoinha 2 (alta)** pela ECM com travas de segurança.
- **Atualização automática no app:** verificação automática nas Releases do GitHub, banner de nova versão, botão *Verificar atualizações* em *Sobre*, download com progresso e instalação nativa Android.
- **Conexão automática por Gatilho de Multimídia:** removido o loop periódico de tentativas; agora o usuário escolhe qualquer multimídia Bluetooth do carro (original ou trocada) como gatilho exato por endereço MAC, ignorando fones/relógios e economizando bateria.
- **Desconexão automática inteligente:** detecta carro desligado (45s de CAN em repouso ou queda do link), salva a viagem automaticamente e encerra o Bluetooth/serviço em segundo plano sem reconectar indevidamente.
- **Cores amigáveis em todo o app:** estado normal na cor natural do tema; **laranja** (nome e valor) para atenção; **vermelho** (nome e valor) para alertas críticos e erros.
- **UX & Estabilidade:** popup modal de carregamento durante conexões e leituras manuais, atualização imediata do status de otimização de bateria ao retornar das configurações do Android e correção de layout no card de bateria.

### `v1.0.0`
- Lançamento inicial: painel ao vivo (Diesel + Flex automático), gráficos em tempo real, leitura e limpeza multi-módulo de erros com catálogo offline, relatório de viagens em tela cheia, manutenção preventiva (DPF, óleo, revisão, escorva da bomba), execução em segundo plano com notificação na tela de bloqueio e Widget Android.

---

## Aviso importante e responsabilidade

- Este é um projeto independente, sem vínculo, afiliação ou endosso de montadoras ou fabricantes de veículos.
- **Segurança no trânsito:** nunca opere o aplicativo enquanto dirige. Utilize apenas com o veículo estacionado ou operado por um passageiro.
- **Manutenção e diagnósticos:** as informações, descrições de códigos e referências de peças são fornecidas exclusivamente para fins informativos e de apoio. Em caso de falhas ativas, luzes de advertência ou dúvidas técnicas, procure um profissional qualificado.
- O uso do aplicativo é de inteira responsabilidade do usuário.

---

<p align="center">
  Criado e desenvolvido por <strong>Roger.Sants</strong>
</p>
