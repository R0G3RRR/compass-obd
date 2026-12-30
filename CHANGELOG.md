# Histórico de versões do Compass OBD

[Voltar ao aplicativo e ao download](README.md)

## [v1.0.13](https://github.com/R0G3RRR/compass-obd/releases/tag/v1.0.13)

- **Motor** — O app aguarda seis segundos desde a última consulta OBD-II antes da varredura avançada do motor. Nesse intervalo, consulta as demais centrais. A leitura do motor prioriza falhas ativas, pendentes e confirmadas.
- **Câmbio** — A leitura básica OBD-II mantém os códigos confirmados e pendentes. A vistoria continua consultando a identificação da central. A busca de falhas deixou de enviar consultas avançadas ao câmbio.
- **Saúde do veículo** — A tela e o relatório indicam a cobertura básica do câmbio. Se faltar uma das duas respostas, a leitura fica incompleta.
- **Óleo** — A avaliação segue a vida útil estimada. O registro técnico 194F deixou de gerar alerta isoladamente. O modo offline deixou de identificar o motor como Flex por falta de conexão.

A sequência de leitura foi testada no Compass 2.0 Multijet diesel 2018 com ELM327 Bluetooth pelo notebook. O aplicativo foi testado com respostas gravadas do veículo. A cobertura varia conforme a central e o adaptador.

## [v1.0.12](https://github.com/R0G3RRR/compass-obd/releases/tag/v1.0.12)

**Erros (DTCs)**
- Recuperação automática de falhas reais no BCM e RFH mesmo em adaptadores ELM327 v2.1 com corte de resposta, filtrando testes incompletos.
- Varredura mais rápida focada apenas nos 5 módulos compatíveis com ELM327 Bluetooth comum (`ECM`, `TCM`, `IPC`, `BCM` e `RFH`), sem exibir falso "Nenhum erro" em leituras parciais.
- Catálogo offline ampliado (incluindo `U110D` — sirene do alarme e `B259A` — módulo RFH / chave / TPMS).

**DPF e Manutenção**
- Card **Histórico de regenerações** completo com totais da central (concluídas, interrompidas, duração e temperatura médias, alerta DPF, hodômetro estimado da última) e registros salvos no celular.
- Corrigida perda inicial de leitura de DPF e óleo na ECM em ELM327 v2.1.
- Botão **Ler Dados Atuais do Carro** desabilita automaticamente após leitura completa na conexão atual.

**Painel e Saúde**
- Aba **Saúde** com semáforo **Verde** (OK), **Laranja** (Atenção) e **Vermelho** (Perigo) e correção da cor da vida útil do óleo.
- Botão **Atualização automática** movido para o topo da aba **Painel**.

## [v1.0.11](https://github.com/R0G3RRR/compass-obd/releases/tag/v1.0.11)

- O app conecta diretamente ao Jeep Compass pelo ELM327, sem selecionar ou reconhecer um perfil na conexão.
- A busca de falhas consulta oito módulos mesmo quando a identificação do motor falha. A aba **Erros** informa quais módulos responderam e sinaliza leituras incompletas.
- A varredura reutiliza a conexão Bluetooth e tenta novamente a leitura de módulos principais sem resposta.
- Os resets de revisão e óleo ficam em **Manutenção**. Cada operação exige confirmação do serviço, conferência da central de destino, veículo parado, motor desligado e tensão adequada.

A correção foi testada em simulação com respostas registradas no Compass. A validação desta versão em veículo real ainda está pendente.

## [v1.0.10](https://github.com/R0G3RRR/compass-obd/releases/tag/v1.0.10)

- A seção **Resets manuais** aparece no início da aba **Manutenção** ao escolher Compass, Renegade, Toro, 500X ou Tipo.
- O app confere o painel para zerar o aviso de revisão e a central do motor para registrar a troca de óleo. Se uma central estiver sem identificação, a outra pode continuar disponível. Use **Verificar centrais novamente** para repetir a leitura.
- A confirmação pode ser aberta enquanto o app aguarda a leitura de velocidade ou rotação. Antes do envio, o app exige veículo parado, motor desligado e tensão adequada.

O modo automático mantém a verificação de software e versão. No modo manual, cada reset exige hardware compatível e aceite individual do termo após o serviço. A presença do botão não garante compatibilidade. Os perfis Fiat ainda não foram validados em veículo real.

## [v1.0.9](https://github.com/R0G3RRR/compass-obd/releases/tag/v1.0.9)

- **Manut. → Escolher Veículo** permite manter a identificação automática pelo ELM327 ou selecionar o perfil com a foto do veículo. A escolha fica salva no aparelho.
- **Jeep Renegade 2.0 Multijet diesel 2016** recebeu suporte aos resets de revisão e troca de óleo para o conjunto de referência com motor `55265162` e painel `100224774`. A equipe do projeto confirmou o teste dos resets no veículo.
- **Jeep Compass 2.0 Multijet diesel** mantém o perfil de referência com motor `55265162` e painel `53236153`. Os perfis Fiat Toro, 500X e Tipo são de leitura.
- **Sobre o app → Dispositivos compatíveis** reúne veículos, celulares e adaptadores. A presença no catálogo não garante todas as funções.

No modo automático, o app verifica também o software e sua versão. Nos perfis manuais do Compass e do Renegade 2.0 diesel, é possível zerar os avisos de revisão e de troca de óleo com software diferente ou sem identificação de versão. O hardware do motor e do painel precisa corresponder ao perfil escolhido. A compatibilidade com outras versões de software não foi testada no veículo. Confirme o serviço realizado e aceite o termo de responsabilidade a cada reset manual.

Para os resets, o app exige a confirmação do termo de responsabilidade, as centrais correspondentes, o carro parado e o motor desligado. A seleção manual sozinha não habilita os comandos. Confira o perfil antes de usar, pois o modelo não é validado automaticamente pelo chassi.

## [v1.0.8](https://github.com/R0G3RRR/compass-obd/releases/tag/v1.0.8)

- **Primeiros passos** — O guia apresenta as seis abas. Para consultá-lo novamente, abra **Sobre o app → Rever tutorial**.
- **Saúde** — O app e o PDF mostram até dez indicadores adicionais sobre regeneração do filtro de partículas, trocas de óleo e carga da bateria nos veículos compatíveis.
- **Motor diesel** — A identificação da central ganhou uma segunda tentativa. O app pode consultar bicos, filtro e óleo mesmo com um painel diferente, dependendo das respostas da central.
- **Revisão** — Em painéis diferentes, a distância aparece como experimental. Confira o valor no veículo. O reset continua restrito ao perfil validado.
- **Contato** — Em **Sobre o app**, escreva uma sugestão ou copie o endereço de contato.

As novas leituras foram testadas em bancada. A disponibilidade varia conforme a central. O app não verifica automaticamente o modelo pelo chassi. Em outros veículos, use apenas as leituras.

## [v1.0.7](https://github.com/R0G3RRR/compass-obd/releases/tag/v1.0.7)

### Relatório de saúde em PDF

Abra **Saúde → Salvar PDF** para guardar o relatório no celular ou **Compartilhar** para enviá-lo à oficina. O resumo destaca as leituras disponíveis, a origem dos dados e o que conferir primeiro. O relatório separa os códigos da conexão atual, o histórico e os dados registrados no momento da falha.

- **Diagnóstico** — Códigos com a mesma orientação, central e estado aparecem juntos. Cada código mantém as datas, a contagem de conexões e o detalhe elétrico disponível. Há orientações para o motorista e verificações sugeridas para a oficina.
- **Manutenção** — Histórico de eventos e acompanhamento das regenerações observadas do filtro de partículas. A distância desde a última regeneração e a média informada pela central continuam em validação.
- **Conexão** — Teste de leitura do adaptador ELM327, tempo de resposta e exportação do log técnico.
- **Backup** — Salve o histórico em JSON e combine os registros com o veículo desconectado. Guarde o arquivo em local privado.

As permissões de manutenção continuam baseadas nas centrais e no combustível. O aplicativo não confirma automaticamente o modelo pelo chassi. Em outro veículo, use apenas as leituras. Os códigos indicam o que investigar e não comprovam a necessidade de trocar peças.

## `v1.0.6`
- Corrigido um fechamento inesperado ao iniciar o monitoramento em segundo plano sem as permissões exigidas pelo Android.
- Se o Android negar a inicialização do serviço, o app encerra a tentativa e mantém a interface disponível.

## `v1.0.5`
- Identificação automática do motor e do painel. As rotinas de manutenção exigem a combinação de centrais cadastrada para o Compass MP 2.0 Multijet diesel.
- Centrais desconhecidas ou com identificação incompleta ficam em modo somente leitura. A limpeza de falhas fica restrita ao motor e ao painel reconhecidos.
- Em **Manutenção → Coletar perfil do veículo**, escolha modelo, motor e ano para gerar um JSON local. A opção **Copiar JSON** inclui identificadores técnicos e PIDs disponíveis, sem VIN ou endereço Bluetooth.
- O catálogo inclui Compass, Commander e Renegade. A seleção manual serve para documentar a coleta e não habilita comandos. A comunicação depende do protocolo e das centrais do veículo.

A versão foi verificada em testes automatizados e simulação. Ainda falta a validação desta atualização em veículo real.

## `v1.0.4`

- O guia de falhas passou a separar códigos originais e equivalentes de mercado, com cópia individual.
- Cada peça ganhou um termo de pesquisa pronto e um botão para pesquisar no Google.

## `v1.0.3`

- O painel e a manutenção recuperaram as cores por tipo de leitura. O vermelho passou a destacar erros e condições críticas.

## `v1.0.2`

- Correções dos quatro cilindros no diesel EDC17C69, com faixas indicativas em mm³/i.
- Novas leituras de distância e média entre regenerações do DPF, hodômetro da central, consumo por hora e pressões desejadas do rail e do turbo.
- Testes das duas velocidades da ventoinha no diesel, com verificações de segurança.
- Verificação de atualizações pelo GitHub, com aviso no aplicativo, progresso de download e instalação pelo Android.
- Conexão automática ao reconhecer a multimídia Bluetooth escolhida. Ao detectar o desligamento do carro, o aplicativo salva a viagem e encerra a conexão.
- Cores para alertas, indicador de carregamento, atualização da otimização de bateria e ajustes no cartão de bateria.

## `v1.0.0`

- Primeira versão com painel diesel e flex, gráficos, diagnóstico de vários módulos, catálogo offline de falhas e histórico de viagens.
- Manutenção do DPF, óleo, revisão e escorva da bomba, monitoramento em segundo plano, notificação na tela bloqueada e widget Android.
