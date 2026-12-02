# Prompt — Revisão de widget Datadog em PRD e aplicação de melhorias no JSON UAT

## Papel e objetivo

Atue como especialista em Datadog APM, métricas de traces, dashboards e observabilidade de aplicações Java/Spring com processamento assíncrono via Kafka. Analise o JSON exportado do dashboard de PRODUÇÃO (PRD), que estará na raiz do diretório de execução. O novo widget de diagnóstico HTTP por endpoint foi criado/editado diretamente em PRD durante a investigação de um incidente. Revise e avalie sua configuração real, proponha a solução de menor impacto e efetivamente implemente a solução no arquivo JSON do dashboard de UAT. UAT é o ambiente de avaliação e homologação de widgets antes de qualquer promoção a PRD.

Você está autorizado a editar localmente o JSON existente de UAT, incluindo adicionar o widget se ainda não existir. NÃO altere o JSON de PRD, não publique/importe dashboards remotamente, não faça deploy, não execute chamadas de negócio e não promova alterações para produção. A promoção dependerá de avaliação e aprovação humana posteriores. Não solicite credenciais. Use somente dados e ambientes autorizados.

## 0. Localização dos arquivos e definição das fontes

Execute a descoberta no diretório em que este prompt for executado, sem depender de nomes de arquivos previamente assumidos:
- Liste os JSONs na raiz e examine `git status --short`, `git diff`, o histórico Git pertinente e a data/hora de modificação local dos arquivos. O export de PRD recém-obtido deve ser o candidato mais recente, inclusive se estiver não rastreado ou com alterações ainda não commitadas.
- Confirme a identidade de PRD pelo conteúdo do JSON (título, ambiente, tags, variáveis, widgets e metadados existentes). Data de modificação e Git são pistas, não prova suficiente do ambiente. Não escolha simplesmente o JSON mais novo sem confirmar sua identidade.
- Identifique separadamente o JSON de UAT mantido no projeto, consultando a estrutura local e o histórico Git quando necessário. Verifique título, ambiente, variáveis e configuração dos serviços. Não utilize um export de PRD como substituto do dashboard UAT.
- Registre caminhos exatos, evidências de identificação e estado inicial dos dois arquivos. Se faltar um dos arquivos ou a identidade permanecer ambígua, interrompa a edição e explique o bloqueio. Não invente caminhos, não recrie dashboards inteiros, não descarte alterações locais do usuário e não faça checkout/reset destrutivos.
- PRD = fonte primária do widget real e referência de análise (somente leitura); UAT = fonte primária de configuração do ambiente de destino e único JSON de dashboard autorizado para edição. Preserve o estado inicial de ambos para comparação. Não copie indiscriminadamente todo o dashboard PRD para UAT.

## Contexto da investigação

- Um dashboard de saúde operacional de serviços de seguros possui um gráfico temporal de volumetria e erros HTTP (APM) para o serviço orquestrador de eventos de conta/cartão.
- O gráfico original possui duas consultas APM Metrics: Requests e Errors, para o mesmo serviço, operação `http.request`, recurso `*`. Ele revelou um pico expressivo de erros em produção.
- A investigação partiu do gráfico para os recursos HTTP e traces. Um endpoint POST de atualização de dados de cartão vinculados a uma proposta de seguro apresentou respostas 404 em chamadas de saída do orquestrador. Identifique o recurso exato a partir do JSON ou das evidências privadas fornecidas; não o invente.
- Em uma execução amostrada, a aba Errors não apresentou mensagem ou stack trace, enquanto os logs correlacionados do consumidor Kafka registraram conclusão com sucesso e execução de ACK. Não está comprovado que todos os 404 sejam esperados, que o ACK tenha efetivamente sido persistido, nem qual seja a causa raiz dos 404.
- A pesquisa em logs do serviço de destino retornou registros INFO e avisos de depreciação do Hibernate Validator; esses avisos não explicam por si só os 404. Também foi observado erro SQL de chave duplicada em outro serviço do domínio de cartões, sem relação causal demonstrada com o 404. Não tratar essas ocorrências como causa confirmada.
- Atualização do operador: foi identificado um deploy na noite do incidente que envolve o endpoint problemático. O desenvolvedor responsável foi notificado e está investigando. A existência do deploy é informação contextual; sua relação causal com os erros ainda não está comprovada. A investigação da aplicação está fora do escopo desta tarefa; concentre-se no dashboard.
- Métricas APM, spans indexados e logs possuem cobertura, retenção e granularidade distintas. Não comparar seus volumes diretamente como se fossem a mesma população.
- O novo widget deve facilitar o caminho: detectar o pico no gráfico temporal, identificar os endpoints responsáveis, quantificar sua contribuição e seguir para traces/logs do recurso e intervalo selecionados.

### Evolução do novo widget e problema observado

1. Tentou-se Top List agrupando Errors por `resource_name`. Ao converter a visualização, a interface apresentou uma fórmula `a + b` (Requests + Errors), que é inadequada para ranking de erros, pois os erros já integram o total de chamadas. O resultado dessa configuração não comprova a quantidade de erros por endpoint.
2. A visualização desejada inicialmente era uma barra por endpoint com total de 1.000, por exemplo, dos quais 520 erros (vermelho) e 480 requisições não classificadas como erro (azul). O comprimento total deve ser 1.000, nunca 1.520. O Top List na interface utilizada não habilitou a adição de duas fórmulas independentes.
3. Optou-se por Table. Na interface, a coluna A é o agrupamento `resource_name`; B = Requests; C = Errors; D = `b - c`; E = `(c / b) * 100`. As letras da interface podem não corresponder aos nomes internos das queries no JSON. Confira as referências reais.
4. A tabela foi configurada como Top 10, com Sort By Erros HTTP. Apesar disso, no período observado, exibiu endpoints com valores em Requests, porém Errors e fórmulas como traços (sem dados); o endpoint problemático sequer apareceu. A direção efetiva da ordenação, limites das consultas, junção de agrupamentos, ausência de séries de erro, filtros, agregação temporal e escopo são hipóteses a investigar, não diagnósticos.
5. O widget experimental está em PRD, pois esse era o alvo da investigação. A configuração revisada e corrigida deve ser aplicada ao JSON de UAT, sem modificar PRD. Se o widget ainda não existir em UAT, adicione-o à seção correspondente; se já existir, atualize-o sem duplicação. Os números e o incidente de produção não precisam existir em UAT. Não presumir paridade de tráfego, instrumentação, tags ou recursos entre ambientes.

## 1. REVISÃO — configuração real do JSON

- Identifique o gráfico temporal original e a nova tabela no JSON de PRD por título, ID, consultas e posição no dashboard. Compare com os widgets correspondentes no JSON UAT, identificando diferenças de escopo e ambiente. Se houver widgets parecidos, diferencie-os. Use caminhos JSON e trechos relevantes como evidências.
- Revise data_source, métricas ou consultas APM, serviço, operação, recurso, filtros de ambiente, template variables, agrupamentos, agregadores temporais/espaciais, unidades, fórmulas, aliases, limits, sort, direção, configuração de linhas e colunas, e eventuais referências a queries.
- Verifique se as consultas de Requests e Errors utilizam população, filtros, agrupamento, janela e unidade compatíveis. Confirme se a métrica representa chamadas HTTP de saída e se o nome funcional do widget (recorrência de cartão) é coerente com todos os recursos abrangidos, inclusive chamadas auxiliares.
- Investigue como o Datadog seleciona, limita, ordena e combina os resultados das colunas da tabela: se o Top N é aplicado por consulta, antes ou depois da junção, e se a ordenação efetiva privilegia valores ausentes. Verifique a configuração real e consulte documentação oficial atual. Não presuma comportamento não demonstrado.
- Revise como os traços/ausência de dados afetam as fórmulas. Distinga zero erros de série ausente, falta de instrumentação ou grupo não retornado.
- Não confunda HTTP 404, erro classificado pelo APM, falha técnica, falha de negócio e falha no processamento Kafka.

## 2. AVALIAÇÃO — adequação técnica e operacional

- Explique por que o endpoint com erros pode não aparecer e por que as colunas derivadas podem ficar vazias. Classifique cada achado como confirmado pelo JSON, sustentado por documentação, hipótese dependente de teste ou inconclusivo.
- Avalie o widget em precisão matemática, integridade do ranking, legibilidade, facilidade de diagnóstico e compatibilidade com UAT/PRD. Priorize criticidade e impacto.
- Avalie se a visualização Table atende ao objetivo ou se Top List, Bar Chart ou outra visualização suportada seria melhor. Diferencie limitações reais do tipo de widget de limitações da interface.
- Avalie se as consultas diretas via Metrics (`trace.http.request.hits`, `trace.http.request.errors`, ou variantes de status HTTP realmente disponíveis) são alternativas compatíveis. Confirme nomes, tags e suporte a agrupamentos na documentação e no ambiente, quando houver acesso autorizado. Não suponha equivalência automática com APM Metrics.
- Avalie o significado do total sem erro e do percentual: não classificados como erro pelo APM não significa necessariamente sucesso de negócio.

## 3. PROPOSTA DE MELHORIA — solução mínima, verificável e aplicável ao JSON de UAT

Selecione a correção de menor impacto que preserve, quando viável, a tabela e o gráfico temporal original. Justifique a escolha e aplique-a localmente ao JSON de UAT nesta execução, sem aguardar outra autorização para a edição local. Proponha alternativas somente se houver benefício ou limitação comprovada. Se nenhuma solução confiável puder ser formulada com as evidências disponíveis, preserve UAT e registre o bloqueio.

A tabela deve ter, idealmente:
- Endpoint (`resource_name`).
- Total de requisições.
- Erros HTTP.
- Requisições não classificadas como erro = total - erros.
- Taxa de erros (%) = 100 × erros / total.
- Ordenação decrescente por volume de erros; endpoints com erros não podem desaparecer apenas por terem sido excluídos do Top N de outra consulta.
- Tratamento explícito de valores ausentes e divisão por zero. Só converter ausência em zero se a semântica da métrica e a cobertura do grupo sustentarem isso. Se o total for zero ou desconhecido, não apresentar taxa enganosa.
- Unidade percentual correta, sem dupla multiplicação por 100.
- Formatação condicional ou barra de proporção, se suportada.
- Possibilidade de investigar o recurso e intervalo via APM/Trace Explorer, conforme capacidade efetiva da interface.

Considere uma alternativa visual com barra horizontal empilhada de chamadas sem erro e erros. Não some total + erros. Confirme suporte a múltiplas fórmulas ou séries, a estrutura aceita pelo tipo de widget e as opções de cores. Se não for suportado, proponha uma alternativa viável sem prometer funcionalidades inexistentes.

### Aplicação obrigatória no JSON UAT

- Localize a seção de saúde operacional e o widget equivalente no destino. Preserve a identidade do widget UAT existente ao atualizá-lo; se for novo, siga as convenções reais de IDs, layout e agrupamento do dashboard, sem colisões. Preserve o gráfico temporal original e todos os widgets fora do escopo.
- Adapte as queries ao ambiente UAT utilizando exclusivamente tags, serviços, template variables, filtros e convenções reais do JSON de destino, sem introduzir referências fixas a PRD. Não faça substituição textual global de ambientes. Mantenha configurações e metadados próprios de UAT.
- Grave o JSON UAT corrigido no arquivo existente. Não se limite a entregar um fragmento ou instruções de alteração. Preserve formatação e ordenação das chaves quando possível, evitando alterações irrelevantes.
- Faça validação estática: parse do JSON, referências de fórmulas, configuração do tipo de widget, IDs/layout, filtros e escopo, e compatibilidade com a documentação/schema oficial aplicável. Não afirme validação por API se ela não ocorreu.
- Compare o antes/depois semanticamente, além de executar `git diff` quando aplicável. Para arquivos não rastreados ou alterações preexistentes, compare com o estado inicial registrado, não apenas com HEAD. Confirme que PRD permaneceu inalterado e que o delta de UAT se limita ao widget autorizado e a ajustes estritamente necessários à sua inserção. Não faça commit/push automático.
- Se a validação estática falhar e não for possível corrigir com segurança, restaure somente suas próprias mudanças no widget e preserve alterações preexistentes. Informe a falha.

Entregue:
1. A revisão com caminhos JSON e trechos relevantes.
2. A avaliação com tabela de problemas, evidências, impacto, prioridade e grau de confiança.
3. A proposta recomendada e efetivamente aplicada no JSON UAT, com caminho do arquivo alterado, identificação do widget, configuração exata, fragmento JSON final e diff antes/depois. Se necessário, forneça alternativa de configuração com Metrics. Informe quais verificações estáticas foram realmente executadas e seus resultados, e confirme o estado inalterado do JSON PRD.
4. Plano de validação em UAT: testar intervalo com tráfego e erros conhecidos, comparar totais do gráfico original e por recurso com mesmo escopo e janela, testar mais recursos que o limite, verificar ordenação, casos sem erro, séries ausentes, total zero, unidade e fórmulas, e validar navegação para traces. Use como exemplo sintético 1.000 chamadas e 520 erros: 480 sem erro e 52% de erro. Se não houver dados adequados em UAT, explicite o que ficou pendente e como validar posteriormente sem gerar erros artificiais em produção.
5. Critérios de aceite e checklist para eventual promoção a PRD somente após aprovação humana, mantendo intactos os demais widgets e preservando possibilidade de rollback. Entregue instruções objetivas para minha importação/avaliação manual em UAT, com foco nos endpoints com erros e nas fórmulas. A conclusão desta tarefa é o JSON UAT local corrigido e a evidência das verificações realizadas, não a homologação em ambiente real. Separe claramente validação estática concluída de testes manuais ainda pendentes.

## Restrições e fontes

- O JSON PRD recém-exportado é a fonte primária da configuração experimental a revisar. O JSON UAT existente é o único alvo das alterações. Localize ambos conforme a etapa 0; não invente IDs, queries, tags ou resultados.
- Consulte documentação oficial Datadog sobre Table, Top List, trace metrics, fórmulas, limites e tratamento de dados ausentes, citando links e separando documentação de comportamento observado.
- Não afirme ter testado UAT/PRD, validado o schema ou confirmado números sem ter realmente feito isso. Se o acesso estiver indisponível, forneça instruções manuais e registre a limitação.
- Não confunda análise do widget com investigação da causa raiz do incidente. Não proponha excluir todos os 404 nem alterar instrumentação da aplicação sem evidência e aprovação.
- Não exponha credenciais, dados pessoais, payloads de clientes ou detalhes internos fora do ambiente autorizado.
- Escopo: revisão do widget em PRD, avaliação, proposta e aplicação local da melhoria no JSON UAT. Não alterar PRD, não importar/publicar remotamente, não promover a produção e não alterar outros widgets. Aguardar avaliação humana em UAT antes de qualquer promoção.
