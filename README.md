# 🎁 Amigo Secreto

![Versão](https://img.shields.io/badge/vers%C3%A3o-3.0-e85d4a?style=flat-square)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-22c55e?style=flat-square)
![Zero Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-f0b95b?style=flat-square)

Aplicação web **100% client-side** para organizar sorteios de Amigo Secreto com privacidade total, restrições inteligentes e convites animados para WhatsApp — sem backend, sem banco de dados e sem spoiler para o organizador.

👉 **[Acessar o Amigo Secreto Pro online](https://hendrickguns.github.io/amigo-secreto/)**

---

## ✨ Funcionalidades

* **🔒 Sorteio Blindado (Zero Spoiler):** O organizador realiza o sorteio e envia os convites sem nunca visualizar quem tirou quem.
* **🎲 Algoritmo Auditado:** Utiliza `crypto.getRandomValues` (CSPRNG) combinado com *backtracking* MRV e auditoria matemática automática pós-sorteio.
* **👥 Grupos e Restrições:** Bloqueia automaticamente sorteios dentro do mesmo grupo/família, evita pares espelhados (`A ↔ B`) e permite restrições manuais individuais.
* **🛡️ Privacidade na URL (`#s=`):** Os dados do convite viajam no fragmento da URL com *salt* aleatório e verificação de integridade (*checksum* FNV-1a), nunca passando por logs de servidor.
* **🎁 Revelação Animada:** Tela exclusiva do convidado com caixa de presente animada, confetes em Canvas, efeito sonoro via Web Audio API, contagem regressiva e aviso de titularidade.
* **📅 Integração com Agenda (`.ics`):** O convidado pode baixar o lembrete do evento para Google Agenda, Apple Calendar ou Outlook sem revelar o nome sorteado.
* **💬 Envio Rápido:** Integração direta com WhatsApp, compartilhamento nativo no celular (`Web Share API`), personalização da mensagem e controle de progresso de envios.
* **💾 Backup Seguro:** Exportação e importação em JSON mantendo os pares protegidos.
* **🎨 3 Temas Visuais:** Noite, Natal e Claro.

---

## 🚀 Como usar

1. **Evento:** Preencha nome, data, horário, valor sugerido, local e escolha o tema visual.
2. **Participantes:** Cadastre individualmente ou cole uma lista completa (aceita formato de planilha/CSV: `Nome, WhatsApp, Grupo, Dica`).
3. **Restrições:** Ative o bloqueio por grupo/família ou adicione restrições específicas entre participantes.
4. **Sorteio & Envios:** Clique em **Sortear Agora** e envie os links secretos pelo WhatsApp ou copie o convite de cada pessoa.

---

## 🛠️ Tecnologias

* **HTML5** semântico e acessível (`ARIA`, navegação por teclado, `prefers-reduced-motion`)
* **CSS3** com variáveis de tema, animações 3D e layout responsivo
* **JavaScript (ES6+)** puro — zero frameworks e zero dependências externas

---

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
