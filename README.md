
# Identidade, acesso e segurança

## Serviços de diretórios no Azure

### Microsoft Entra ID

O **Microsoft Entra ID** (anteriormente Azure Active Directory ou Azure AD) é um serviço de gerenciamento de identidade e acesso baseado em nuvem. Ele fornece autenticação segura, proteção de identidade, acesso condicional e governa usuários e dispositivos para aplicativos na nuvem (como Microsoft 365 e Azure) e locais.

Principais recursos e benefícios:

* Segurança de identidade:  Proteção contra ataques de identidade, detecção de riscos e gerenciamento de acesso privilegiado.

* Suporte a SSO(Single Sign-On ou Logoff Único) para simplificar o acesso a milhares de aplicões SaaS.

* Gestão de identidaddes: Serviços de diretório, governança e relatórios de segurança.

* ID Verificada: Serviços para credenciais verificáveis, permitindo interações seguras e confiáveis.

Possui mais de uma forma de licenciamento: 

* Entra ID gratuito, incluído com assinaturas comerciais do Azure, Microsoft 365, Office 365, Dynamics 365. Não adequado para ambientes de produção.

* Entra ID P1: Focado em empresas com necessidades de segurança avançados.

* Entra ID P2: proteção máxima premium.

O serviço permite gerenciar identidades híbridas, conectando o Active Directory local à nuvem. 

### Microsoft Entra Domain Services

Benefícios dos serviços de domínio baseados em nuvem sem gerenciar os controladores de domínio.

Use os Serviços de Domínio para dar suporte a aplicativos herdados que dependem de protocolos Active Directory Domain Services (AD DS) e não podem ser facilmente modificados para usar a autenticação moderna. Ao executar esses aplicativos em um domínio gerenciado em Azure, você pode levantar e deslocar cargas de trabalho dependentes do AD para a nuvem sem estender ou operar sua infraestrutura do AD DS local no Azure.

Execute aplicativos herdados (que não podem utilizar os padrões de autenticação modernos) na nuvem.


## Métodos de autenticação no Azure

### Autenticação vs autorização

**Autenticação:** Identifica a pessoa ou serviço buscando acesso a um recurso, garantingo acesso de credenciais legótimas. Não garante, por si mesma, acesso a nenhum recurso.

**Autorização:** determina o nível de acesso da pessoa ou serviço autenticado, quais dados eles podem acessar e o que fazer com eles.

**MFA(autenticação multi fator):** exige dois ou mais elementos para autenticação completa (algo que você sabe, algo que você possui, algo que você é).


## Identidades externas e o acesso de convidado no Azure

**Microsoft Entra External ID B2B:** é uma solução segura que permite colaboração com usuários externos (parceiros, fornecedores, convidados) usando suas próprias credenciais. Ele facilita o acesso a aplicativos corporativos e recursos do M365 (Teams, SharePoint) sem a necessidade de criar contas internas novas. Integra-se com contas Google, Facebook e identidades sociais ou corporativas existentes

Principais recursos do B2B no Microsoft Entra External ID:

* Colaboração B2B (B2B Collaboration): Convida usuários externos para colaborar, permitindo o uso de credenciais sociais ou corporativas existentes.

* Conexão Direta B2B (B2B Direct Connect): Estabelece uma relação de confiança mútua entre locatários para recursos do Teams (Canais Compartilhados), sem que o usuário precise ser um "convidado" no diretório.

* Autenticação Flexível: Suporte para senhas de uso único (OTP) por e-mail, redes sociais (Google, Facebook) e provedores de identidade corporativa (SAML/WS-Fed).

* Controle de Acesso: Os administradores gerenciam quem tem acesso a quais aplicativos por meio do centro de administração do Microsoft Entra.

* Segurança: Suporte a políticas de Acesso Condicional para usuários convidados, garantindo que a segurança da organização não seja comprometida.

**Nota importante:** Desde 1º de maio de 2025, o Azure AD B2C não está mais disponível para compra para novos clientes, mas continuará funcionando para antigos. Veja as referências.

**B2C do Identidades Externas do Azure AD:** solução de gerenciamento de acesso e identidade de clientes (CIAM) baseada em nuvem, permitindo autenticação escalável para milhões de usuários em aplicativos web/móveis. Ele suporta logins via redes sociais (Facebook, Google), contas corporativas ou locais (e-mail/senha), com personalização total da experiência do usuário

Principais Recursos do Azure AD B2C:

* Identidades Externas: Permite a federação com provedores de identidade social (Facebook, Google, X) e empresarial (OAuth 2.0, OpenID Connect, SAML).
* Marca Personalizada: A página de login pode ser totalmente adaptada à identidade visual da empresa.
Segurança e Escalabilidade: Suporta milhões de usuários e lida automaticamente com ameaças como ataques de força bruta e negação de serviço.
* Fluxos de Usuário e Políticas: Permite configurar facilmente fluxos de cadastro, entrada e redefinição de senha, ou usar políticas personalizadas complexas.
* Acesso de Logon Único (SSO): Proporciona uma experiência de login unificada em múltiplos aplicativos da marca. 


## Acesso Condicional do Entra.

O **Acesso Condicional** é utilizado para reunir sinais, tomar decisões e impor políticas organizacionais.

É uma ferramenta de segurança baseada em políticas que analisa sinais como usuário, localização, dispositivo e risco para permitir ou bloquear o acesso a aplicativos. Ele atua após a autenticação primária, exigindo MFA, dispositivos compatíveis ou bloqueando logins suspeitos para proteger recursos. 

**Componentes Principais de uma Política:**

* Atribuições: Quem (usuários/grupos) e o que (aplicativos de nuvem).
* Condições: Localização (IP/Países), plataforma do dispositivo (iOS, Android, Windows), ou comportamento de risco.
* Controles de Acesso: Conceder acesso (com MFA ou dispositivo gerenciado) ou Bloquear. 

**Casos de Uso Comuns:**

* Exigir autenticação multifator (MFA) para administradores ou acessos remotos.
* Bloquear o acesso de países específicos ou localizações não confiáveis.
* Forçar o uso de dispositivos aderentes ao Microsoft Intune.
Bloquear protocolos de autenticação herdados (legados)

## Controle de acesso baseado em função(RBAC)

é um sistema de autorização que gerencia o acesso aos recursos do Azure, definindo quem pode acessar, o que podem fazer e onde. Baseia-se em três elementos: entidade de segurança (usuário/grupo), definição de função (permissões como ler/gravar) e escopo (nível de aplicação), garantindo segurança e governança escalável.

**Componentes Principais do Azure RBAC:**

* Entidade de Segurança (Principal): Objeto que representa um usuário, grupo, entidade de serviço ou identidade gerenciada.
* Definição de Função (Role Definition): Conjunto de permissões (ex: Proprietário, Colaborador, Leitor).
* Escopo (Scope): Nível do recurso onde a permissão se aplica: Grupo de Gerenciamento, Assinatura, Grupo de Recursos ou Recurso. 

**Principais Funções Incorporadas (Built-in Roles):**

* Proprietário (Owner): Acesso total, incluindo permissão para delegar acesso a terceiros.
*Colaborador (Contributor): Pode gerenciar todos os recursos, mas não pode conceder acesso.
* Leitor (Reader): Permite exibir recursos, mas sem realizar alterações. 

**Destaques:**

* Segurança Refinada: Permite a separação de tarefas, concedendo apenas o acesso necessário (princípio do menor privilégio).
* Gerenciamento: O acesso pode ser definido no Portal do Azure, CLI, PowerShell ou APIs REST.
RBAC vs. ABAC: O Azure também suporta Controle de Acesso Baseado em Atributo (ABAC) para regras mais granulares baseadas em características.

## Confiança zero

Confiança Zero (Zero Trust) é uma filosofia de segurança cibernética baseada no princípio "nunca confie, sempre verifique". Ela assume que ameaças existem dentro e fora da rede, exigindo autenticação rigorosa para cada usuário, dispositivo e fluxo de dados, eliminando a confiança implícita baseada apenas na localização física ou de rede. 

![zero trust](images/01-zero-trust.png)

## Proteção completa

* Uma abordagem em camadas para proteger sistemas de computador.

* Fornece vários níveis de proteção. 

* Ataques contra uma camada são isolados das 
camadas subsequentes.

![segurança em camadas](images/02-camadas.png)

## Microsoft Defender para Nuvem

**Nota importante:** O Microsoft Defender para Nuvem está se expandindo para o portal do Defender para fornecer uma experiência de segurança unificada em ambientes de nuvem e código. Como parte dessa expansão, alguns recursos agora estão disponíveis no Microsoft Defender Portal e recursos adicionais serão adicionados ao portal do Defender ao longo do tempo.

O Microsoft Defender para Nuvem é um serviço de monitoramento que fornece proteção contra ameaças nos datacenters do Azure e locais.

* Fornece recomendações de segurança.
* Detecta e bloqueia malware.
* Analisar e identifica ataques potenciais.
* Controle de acesso just-in-time para portas.
* Conexão com AWS e Google Cloud, suportando multi-cloud.

![Windows defender cloud](images/03-windows-defender-cloud.png)

# Referências e leituras adicionais

[Descrever a identidade, o acesso e a segurança do Azure
(12 unidades)](https://learn.microsoft.com/pt-br/training/modules/describe-azure-identity-access-security/)

[O que é o Microsoft Entra?
](https://learn.microsoft.com/pt-br/entra/fundamentals/what-is-entra)

[O que é Microsoft Entra Domain Services?
](https://learn.microsoft.com/pt-br/entra/identity/domain-services/overview)

[Visão geral: colaboração B2B com convidados para sua força de trabalho
](https://learn.microsoft.com/pt-br/entra/external-id/what-is-b2b#:~:text=experiências%20de%20integração.-,Integrar-se%20aos%20Provedores%20de%20identidade,de%20identidade%20para%20ID%20externo.)

[Adicionar um provedor de identidade ao tenant do Azure Active Directory B2C](https://learn.microsoft.com/pt-br/azure/active-directory-b2c/add-identity-provider#:~:text=Você%20pode%20configurar%20o%20Azure,identidade%20às%20suas%20políticas%20personalizadas.)

[Documentação do Acesso Condicional do Microsoft Entra
](https://learn.microsoft.com/pt-br/entra/identity/conditional-access/)

[O que é o RBAC do Azure (controle de acesso baseado em função do Azure)?](https://learn.microsoft.com/pt-br/azure/role-based-access-control/overview)

[Segurança de Confiança Zero no Azure](https://learn.microsoft.com/pt-br/azure/security/fundamentals/zero-trust)

[O que é o Microsoft Defender para Nuvem?](https://learn.microsoft.com/pt-br/azure/defender-for-cloud/defender-for-cloud-introduction)