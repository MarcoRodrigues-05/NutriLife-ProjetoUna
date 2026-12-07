# NutriLife — Nutrição Integrada

Aplicativo móvel para nutricionistas organizarem seus pacientes, calcularem indicadores nutricionais e prepararem planos alimentares. A dieta pode ser exportada em PDF e compartilhada com o paciente pelo menu de compartilhamento do celular.

O projeto foi desenvolvido em 2025 como trabalho de **Gestão e Qualidade de Software**, no quarto semestre da graduação, em parceria com o curso de Nutrição da Una Sete Lagoas. A equipe trabalhou em sprints semanais e usou reuniões com o curso de Nutrição para alinhar requisitos e validar funcionalidades.

## O que o aplicativo faz

- Cadastro e login de nutricionistas.
- Cadastro e consulta de pacientes, com histórico de dietas na tela de detalhes.
- Criação de dietas vinculadas ao paciente, organizadas por refeições e alimentos.
- Cálculo de IMC, taxa metabólica basal e gasto energético total (GET).
- Geração e compartilhamento da dieta em PDF diretamente pelo aplicativo.

Na entrega acadêmica, a tela de diploma permite selecionar, fotografar e pré-visualizar uma imagem. O envio para o servidor e a verificação do documento ficaram fora da implementação. O atalho de seleção de paciente para criar dieta usa um identificador fixo. Para demonstrar o fluxo associado à conta logada, abra **Meus pacientes**, selecione um paciente e inicie a dieta pela tela de detalhes.

## Tecnologias e estrutura

| Camada | Tecnologias | Código |
| --- | --- | --- |
| Aplicativo móvel | React Native, Expo SDK 54, TypeScript, React Navigation e Axios | [frontend/list/myList](frontend/list/myList) |
| API REST | Java 17, Spring Boot, Spring Web e Spring Data JPA | [backend](backend) |
| Persistência | MySQL e Hibernate | [Entidades](backend/src/main/java/com/nutrilife/backend/model) |
| PDF e compartilhamento | Expo Print e Expo Sharing | [Tela de detalhes do paciente](frontend/list/myList/src/pages/detalhesPaciente/index.tsx) |

A API agrupa as operações em três recursos. [Veja os controllers.](backend/src/main/java/com/nutrilife/backend/controller)

| Recurso | Operações |
| --- | --- |
| `/nutricionistas` | Cadastro e login |
| `/pacientes` | Cadastro, consulta por ID e listagem por nutricionista |
| `/dietas` | Cadastro, consulta por ID, listagem por paciente ou nutricionista e exclusão |

## Como executar localmente

Tenha Java 17, um servidor MySQL, Node.js 20.19 ou superior e npm. Para abrir o app, use um emulador Android ou um aparelho com um cliente Expo compatível com o SDK 54.

### 1. Banco de dados e API

Crie o banco no MySQL.

```sql
CREATE DATABASE IF NOT EXISTS nutrilife CHARACTER SET utf8mb4;
```

Em um terminal PowerShell, a partir da raiz do repositório, informe as credenciais do seu MySQL e inicie a API com o Maven Wrapper.

```powershell
$env:SPRING_DATASOURCE_USERNAME = "seu_usuario_mysql"
$env:SPRING_DATASOURCE_PASSWORD = "sua_senha_mysql"
cd backend
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS, use `./mvnw spring-boot:run` dentro de `backend` após exportar as mesmas variáveis. A API usa a porta `8080` e cria ou atualiza as tabelas com Hibernate. Se o MySQL usar outro host ou porta, configure também `SPRING_DATASOURCE_URL`.

### 2. Aplicativo

Ajuste a `baseURL` em [src/services/api.ts](frontend/list/myList/src/services/api.ts). Use `http://10.0.2.2:8080` no emulador padrão do Android ou `http://IP_DO_COMPUTADOR:8080` em um aparelho na mesma rede do computador que roda a API.

Em outro terminal, a partir da raiz do repositório:

```bash
cd frontend/list/myList
npm ci
npm start
```

Para demonstrar o fluxo principal, cadastre um nutricionista e um paciente fictício, abra os detalhes do paciente, crie uma dieta e volte ao histórico para gerar e compartilhar o PDF.

## Documentação acadêmica

- [Relatório da segunda etapa](Documentos%20para%20a%20entrega/EntregasegundaetapadaA3BernardoMarquesTostaLanza_20251113091217.docx), com diagramas UML e protótipos das telas iniciais.
- [Apresentação final](Documentos%20para%20a%20entrega/Intergrantes.pdf), com integrantes, funcionalidades, tecnologias e processo de desenvolvimento.
