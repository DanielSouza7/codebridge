# CodeBridge

**Tecnologia que inclui. Trabalho que transforma.**

![Status: Beta](https://img.shields.io/badge/status-beta%20%7C%20demo-5B36A6)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HackTech 2026](https://img.shields.io/badge/HackTech-2026-00F0FF?labelColor=0A0E27&color=00F0FF)

> **Versão beta — protótipo demonstrativo.** Projeto desenvolvido em equipe durante três dias, **3, 4 e 5 de dezembro de 2026**, especificamente para o **2º HACKTECH SINDESEI – CONECTA DF 2026**. Esta versão foi criada para validar o conceito e demonstrar a experiência de uso da plataforma, não sendo um sistema pronto para produção.

## Sobre o projeto

A **CodeBridge** é uma proposta de plataforma web que conecta empresas interessadas em melhorar a acessibilidade digital de seus sites a profissionais de Tecnologia da Informação capacitados para implementar essas melhorias.

O projeto nasceu a partir de um desafio do HackTech voltado à articulação entre inovação tecnológica, empreendedorismo e empregabilidade qualificada para a resolução de problemas reais do Distrito Federal.

A proposta é transformar barreiras de acessibilidade digital em oportunidades de trabalho remunerado, promovendo inclusão, autonomia e geração de renda por meio da tecnologia.

### O problema

Sites e sistemas digitais podem apresentar barreiras como contraste insuficiente, imagens sem descrição alternativa, formulários pouco acessíveis e dificuldades de navegação por teclado. Essas limitações podem comprometer o acesso de pessoas com deficiência, idosos e outros usuários a serviços e informações.

Ao mesmo tempo, profissionais de TI precisam de oportunidades para aplicar seus conhecimentos, adquirir experiência e construir portfólio.

### Nossa solução

A CodeBridge propõe reunir diagnóstico de acessibilidade, contratação de profissionais, acompanhamento de projetos e verificação das melhorias em uma única plataforma.

**A inteligência artificial identifica e verifica. O profissional de TI implementa as mudanças.** A IA é concebida como uma ferramenta de apoio à análise e ao controle de qualidade, e não como substituta do trabalho humano.

## Como a plataforma funciona

1. A empresa informa a URL de seu site.
2. Um diagnóstico identifica barreiras de acessibilidade e explica seus impactos.
3. A empresa seleciona as melhorias que deseja contratar.
4. O sistema sugere um orçamento, que pode ser ajustado pela empresa.
5. O projeto é publicado para profissionais de TI.
6. Empresa e profissional negociam e formalizam a contratação.
7. O profissional implementa as melhorias solicitadas.
8. Uma nova análise compara o site atualizado com o diagnóstico inicial e o escopo contratado.
9. A empresa avalia a entrega e aprova as modificações, seguindo para a liberação do pagamento.

O fluxo acima representa a visão do produto. Na versão beta, as etapas são demonstradas com informações e operações simuladas.

## Funcionalidades da demonstração

| Ambiente | Funcionalidades |
| --- | --- |
| **Empresa** | Dashboard, inserção de URL, diagnóstico ilustrativo, seleção de melhorias, orçamento editável, publicação e acompanhamento de projetos. |
| **Profissional de TI** | Projetos disponíveis, filtros, negociação, perfil, portfólio, níveis profissionais, entrega de melhorias e recebimentos simulados. |
| **Contratação** | Chat local, propostas e contrapropostas, aceite das partes, fluxo de confidencialidade e simulação de pagamento com taxa de 5%. |
| **Controle de qualidade** | Comparação demonstrativa da entrega, aprovação, solicitação de ajustes, avaliações e cancelamento. |
| **Administração** | Indicadores, consulta de usuários, informações financeiras, análise de disputas e configurações demonstrativas. |
| **Acessibilidade** | Central de preferências com tamanho de fonte, temas, alto contraste, escala de cinza, simulação de daltonismo, destaque de links e foco, espaçamento e leitura em voz alta (quando suportada pelo navegador). |

O protótipo permite alternar entre os ambientes de empresa, profissional e administrador para acompanhar a jornada de diferentes usuários.

## Tecnologias utilizadas

- **HTML5:** estrutura semântica da aplicação.
- **CSS3:** estilização, identidade visual e adaptação a diferentes larguras de tela.
- **JavaScript (Vanilla JS):** navegação, interações, estados e regras demonstrativas.
- **LocalStorage:** armazenamento local dos dados fictícios e das preferências de acessibilidade, quando disponível no navegador.
- **Web Speech API:** recurso de leitura em voz alta, dependendo do suporte do navegador.

O protótipo é autocontido: HTML, CSS, JavaScript e imagens da marca estão incorporados ao mesmo arquivo. Não requer frameworks, dependências externas, servidor ou banco de dados para a demonstração.

## Inteligência artificial: arquitetura proposta

A integração real da IA é uma etapa futura. Para a versão funcional, propõe-se uma arquitetura híbrida que combine auditoria automatizada, um modelo de linguagem pré-treinado e uma base de conhecimento especializada.

| Tecnologia proposta | Responsabilidade |
| --- | --- |
| Playwright | Acessar e coletar evidências das páginas web autorizadas. |
| axe-core / Lighthouse | Executar verificações automatizadas de acessibilidade. |
| API da OpenAI (GPT) | Interpretar evidências, explicar problemas e comparar resultados. |
| RAG (Retrieval-Augmented Generation) | Recuperar trechos relevantes de uma base de conhecimento com referências como WCAG 2.2 e eMAG. |
| Supabase / PostgreSQL / pgvector | Persistir dados e apoiar a recuperação de informações especializadas. |

A IA terá dois papéis: **diagnóstico inicial** e **verificação das melhorias contratadas após a implementação pelo profissional**. O processo deverá distinguir resultados comprovados de itens que exigem testes manuais e validação humana.

Essa arquitetura ainda não está integrada ao HTML demonstrativo. O protótipo não faz auditorias reais nem altera o código de sites externos.

## Identidade visual e acessibilidade

A interface adota uma identidade tecnológica com a seguinte paleta oficial:

| Cor | HEX | Aplicação |
| --- | --- | --- |
| Gaming Black | `#0A0E27` | Fundo predominante |
| Daisy Bush | `#5B36A6` | Cor secundária |
| Cyber Cyan | `#00F0FF` | Destaques e ações |
| Dark Surface | `#151A35` | Cards e superfícies |

O projeto tem como meta os critérios aplicáveis do nível AA das **WCAG 2.2**, com atenção à legibilidade, responsividade, navegação por teclado e personalização visual. A conformidade integral ainda depende de auditoria e testes com tecnologias assistivas e usuários reais.

## Como executar localmente

1. Baixe ou clone este repositório.
2. Localize o arquivo `index.html`.
3. Abra-o em um navegador atualizado, como Google Chrome ou Microsoft Edge.
4. Utilize os acessos demonstrativos para explorar os diferentes ambientes.

Não é necessário instalar Node.js, configurar chaves de API ou executar comandos de instalação. Utilize apenas informações fictícias nos formulários e nas simulações. Para iniciar uma nova jornada, utilize a opção **Reiniciar demo** na interface.

## Limitações da versão beta

- O diagnóstico e a comparação final utilizam dados ilustrativos, independentemente da URL informada.
- Não há autenticação segura, back-end ou banco de dados remoto.
- Negociações e mensagens são simuladas localmente, sem comunicação real entre usuários.
- Contratos, assinaturas e pagamentos são demonstrativos, sem validade jurídica ou movimentação financeira.
- O envio de arquivos registra apenas nomes de arquivos localmente; não há armazenamento remoto ou compartilhamento real de código-fonte.
- Não utilize dados pessoais, financeiros ou documentos reais na demonstração.

## Próximos passos

- [ ] Implementar o back-end e a autenticação com controle de acesso por perfil.
- [ ] Integrar ferramentas de auditoria automatizada e o modelo de IA com RAG.
- [ ] Implementar a comparação de evidências antes e depois das melhorias contratadas.
- [ ] Estruturar armazenamento seguro de projetos, mensagens e arquivos.
- [ ] Integrar serviços habilitados de assinatura e intermediação de pagamentos.
- [ ] Realizar testes de acessibilidade, segurança e usabilidade.
- [ ] Validar a proposta com empresas, profissionais de TI e usuários com diferentes necessidades de acessibilidade.

## Contexto de desenvolvimento

- **Evento:** 2º HACKTECH SINDESEI – CONECTA DF 2026.
- **Período:** 3, 4 e 5 de dezembro de 2026.
- **Duração:** 3 dias de desenvolvimento em equipe.
- **Eixos relacionados:** Inteligência Artificial e Tecnologias Emergentes; Acessibilidade Digital, Inclusão Social e Diversidade; Geração de Empregos e Renda via TI.
- **Entrega:** protótipo web navegável (versão beta).

## Créditos

Projeto desenvolvido colaborativamente pela equipe OctaCode durante o HackTech 2026. Este repositório apresenta o protótipo demonstrativo para fins de portfólio e documentação da experiência de desenvolvimento.
OctaCode: Breno Arraes, Daniel Souza, Erick Rodrigues, Gabriel Luna, Greiciele Bonina, Gustavo Martins, Luana Silva, Sara Oliveira.

---

**CodeBridge — conectando tecnologia, acessibilidade e oportunidades.**
