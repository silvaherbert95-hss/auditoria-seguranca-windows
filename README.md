# 🔐 Auditoria de Segurança — Windows 11

Auditoria de segurança feita no meu próprio notebook pessoal, como atividade prática do **Módulo 5: Segurança do Sistema** do curso de Cibersegurança da IBM.

O objetivo foi criar um plano para proteger um sistema operacional real, avaliando cinco frentes: **atualizações, portas e dispositivos, registro de eventos, controle de acesso e backup**.

---

## 🖥️ Ambiente

| Item | Detalhe |
|---|---|
| Equipamento | Notebook de uso pessoal |
| Sistema | Windows 11 Home |
| Antivírus | Microsoft Defender |
| Hardware de segurança | TPM 2.0 (Intel PTT) |

---

## 🔎 Principais achados

> O painel da Segurança do Windows indicava **"nenhuma ação necessária"**, mas a verificação detalhada mostrou proteções desativadas.

### 1. Proteção contra ransomware desativada por padrão

O recurso **Acesso a pastas controladas** impede que aplicativos não autorizados alterem arquivos nas pastas pessoais. Estava desativado e foi ativado durante a auditoria.

| Antes | Depois |
|---|---|
| ![Ransomware antes](imagens/1_ransomware_antes.png) | ![Ransomware depois](imagens/2_ransomware_depois.png) |

### 2. Disco criptografado, mas sem proteção de chave

Verificação feita com `manage-bde -status C:` (terminal como administrador):

![manage-bde](imagens/3_criptografia_manage-bde.png)

- **Porcentagem criptografada:** 100% (XTS-AES 128)
- **Status da proteção:** desativada
- **Protetores de chave:** nenhum

Ou seja, a chave de criptografia estava armazenada sem proteção. Na prática, quem removesse o SSD conseguiria ler os dados.

### 3. Nenhum backup configurado

Lacuna mais crítica da análise: falha de hardware, ransomware ou perda do equipamento resultariam em perda total dos arquivos.

---

## 📋 Plano de proteção

### 1. Atualizações
![Windows Update](imagens/5_windows_update.png)

- Windows Update automático, sem pausas, sistema em dia
- Definições do Defender atualizadas
- **Avaliação:** frequência suficiente para correções de segurança
- **Ação:** verificar drivers e firmware (BIOS) mensalmente pelo utilitário do fabricante

### 2. Portas e dispositivos
Aplicação do conceito de **redução da superfície de ataque**:

| Dispositivo | Decisão |
|---|---|
| Bluetooth | Desligado por padrão; ligado apenas durante o uso (caixa de som) |
| Webcam / microfone | Permissões restritas aos apps necessários |
| USB | Reprodução Automática desativada |
| Wi-Fi | Necessário; rede doméstica com WPA2/WPA3, redes externas como públicas |
| HDMI | Sem risco relevante |

### 3. Registro de eventos
![Logs do Windows](imagens/4_logs_eventos.png)

- Logs de **Sistema, Aplicativo, Segurança e Instalação** ativos no Visualizador de Eventos (`eventvwr`)
- Análise do log de Segurança pelos IDs **4624** (login com sucesso) e **4625** (login com falha); nenhuma falha encontrada
- Fontes complementares: histórico de proteção do Defender e histórico de bloqueio do Acesso a pastas controladas
- **Limitações:** a edição Home não possui auditoria avançada; os logs têm tamanho máximo e sobrescrevem eventos antigos
- **Ação:** revisão mensal do log de Segurança

### 4. Controle de acesso
- Login por **PIN do Windows Hello**, vinculado ao TPM (funciona apenas neste dispositivo e bloqueia após tentativas erradas)
- **Secure Boot** e **Isolamento de núcleo** ativos
- Bloqueio automático por ausência + hábito de `Win + L`
- **Melhorias recomendadas:**
  - Verificação em duas etapas (2FA) em e-mail, serviços do governo, GitHub e bancos
  - Gerenciador de senhas
  - Conta padrão no dia a dia e conta de administrador separada

### 5. Backup
Plano em etapas até a **regra 3-2-1** (3 cópias, 2 mídias diferentes, 1 fora de casa):

1. **Imediato:** código no GitHub; documentos críticos na nuvem, com envio manual (sem sincronização automática, para não esgotar a cota gratuita)
2. **Curto prazo:** cópia semanal em pendrive
3. **Médio prazo:** HD externo com o **Histórico de Arquivos** do Windows

---

## ⚖️ Risco aceito

| Risco | Decisão | Gatilho para revisão |
|---|---|---|
| Disco sem protetores de chave | Aceito temporariamente — equipamento de uso exclusivamente doméstico | Ativar TPM + chave de recuperação se o notebook sair de casa ou for para manutenção |

Nem todo risco precisa ser corrigido imediatamente: a decisão foi tomada de forma consciente, considerando probabilidade, impacto e usabilidade, e ficou documentada.

---

## 🛠️ Ferramentas e comandos utilizados

| Ferramenta | Uso |
|---|---|
| `winver` | Identificação da versão do sistema |
| `manage-bde -status C:` | Verificação do estado da criptografia do disco |
| `eventvwr` | Análise dos logs de eventos |
| Segurança do Windows | Antivírus, firewall, ransomware, TPM, Secure Boot |
| Configurações do Windows | Atualizações, contas, opções de entrada, dispositivos |

---

## 💡 Lições aprendidas

- **Verifique cada controle, não confie no resumo.** O painel principal indicava tudo certo, mas havia proteções desligadas.
- **Segurança x usabilidade:** algumas proteções (como a criptografia vinculada à nuvem) trazem efeitos colaterais; a solução é entender a causa e buscar alternativas.
- **Backup é a proteção mais negligenciada** e a que mais faz diferença em incidentes reais.
- **Saber o que não divulgar:** os prints deste repositório foram editados para remover dados pessoais.

---

## 📌 Próximos passos

- [ ] Implementar backup (GitHub + nuvem + pendrive)
- [ ] Ativar protetores de chave da criptografia (TPM + chave de recuperação)
- [ ] Separar conta de administrador da conta de uso diário
- [ ] Ativar 2FA em todas as contas importantes

---

**Herbert Silva dos Santos** — Estudante de Análise e Desenvolvimento de Sistemas, em transição para Cibersegurança
[LinkedIn](https://www.linkedin.com/in/herbert-silva-dos-santos-268ab9365/)
