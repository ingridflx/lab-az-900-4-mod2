# Laboratório 4 - Módulo 2 | Curso AZ-900 (DIO)
## Descrição
Este laboratório aborda a **sincronização de usuários entre ambientes on-premises e a nuvem**, além de explorar roles, permissões e logs de autenticação no Azure Active Directory (Azure AD). O objetivo é aprender a gerenciar identidades de forma centralizada e compreender como os usuários interagem com o ambiente de nuvem.
---
## Tópicos Abordados
### 1. Sincronização de Usuários (On-Premises → Nuvem)
- **Objetivo:** Integrar usuários locais (on-premises) ao Azure AD.
- **Observação Importante:** Não é possível criar um usuário **primeiro na nuvem e replicar para o ambiente on-premises**. A replicação ocorre apenas do on-premises para a nuvem.
- **Ferramenta utilizada:** Azure AD Connect.
- **Passos principais:**
 1. Instalar e configurar o Azure AD Connect no servidor on-premises.
 2. Selecionar os domínios e unidades organizacionais (OUs) a serem sincronizadas.
 3. Configurar filtros de sincronização caso necessário.
 4. Validar a sincronização de usuários no portal Azure.
---
### 2. Roles e Administradores
- **Função:** Permite atribuir permissões específicas para usuários e grupos dentro do Azure AD.
- **Tipos de roles comuns:**
 - **User Administrator:** Gerencia usuários e grupos.
 - **Global Administrator:** Acesso completo a todos os recursos.
 - **Billing Administrator:** Gerencia faturas e assinaturas.
- **Prática:**
 - Criar ou atribuir roles a usuários.
 - Verificar o efeito da role atribuída nas permissões disponíveis no portal.
---
### 3. Aba de Usuários
- **Objetivo:** Observar informações detalhadas sobre cada usuário.
- **Campos principais:**
 - **Tipo de usuário:** Cloud ou sincronizado (On-Premises).
 - **Identidade:** Nome de usuário principal (UPN) e fonte da identidade.
 - **Status de sincronização:** Indica se o usuário está sincronizado do on-premises.
- **Prática:**
 - Navegar na aba de usuários.
 - Filtrar por tipo de usuário e status de sincronização.
 - Conferir atributos de cada usuário, incluindo e-mail e grupos aos quais pertencem.
---
### 4. Sign-in, Logs e Auditoria
- **Objetivo:** Monitorar como e quando os usuários acessam o ambiente Azure.
- **Informações disponíveis:**
 - Data e hora do login.
 - Local e dispositivo de acesso.
 - Sucesso ou falha da autenticação.
- **Prática:**
 - Acessar o **Azure AD → Sign-ins**.
 - Filtrar logs por usuário ou status de login.
 - Analisar padrões de acesso e possíveis alertas de segurança.
---
## Conclusão
O laboratório permitiu compreender a importância da **centralização de identidades** e do monitoramento de acessos em ambientes híbridos (on-premises + nuvem). Também reforçou que a sincronização é unidirecional (do local para a nuvem) e que roles e logs são essenciais para segurança e gestão de usuários.
---
