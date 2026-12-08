# AetherOS *(Codinome Provisório)*

> **Um sistema operacional de próxima geração construído 100% do zero em Rust e Zig — projetado para hardware moderno, segurança por capacidades, transferência Zero-Copy e integração nativa com IA (MCP).**

---

## Por que criar um Sistema Operacional do zero?

Os sistemas atuais carregam mais de 30 anos de código legado criado na época dos HDs mecânicos, processadores de 1 núcleo e kernels monolíticos onde um único driver com defeito derruba o computador inteiro.

O **AetherOS** nasce limpo, focado exclusivamente em hardware moderno (UEFI, SSDs NVMe, CPUs multi-core e GPUs atuais) para unir:
- **A velocidade e liberdade do Linux** (fluxo de dados *Zero-Copy* e arquitetura *Tickless* orientada a eventos).
- **A fluidez e segurança do macOS** (sistema base imutável, permissões visuais estilo smartphone e interface acelerada direto na GPU).
- **Arquitetura Nativa para IA** (barramento estruturado estilo *Model Context Protocol* com chaves temporárias de permissão, sem assistentes pesados consumindo RAM em segundo plano).

---

## Pilares da Arquitetura

1. **Microkernel Híbrido (`Rust` + `Zig`):**
   - **Boot e HAL em Zig:** Isola os detalhes físicos do hardware (`hal/arch/x86_64`, já preparado para receber `aarch64` e `riscv64`).
   - **Microkernel em Rust (`#![no_std]`):** Segurança de memória garantida na compilação. Todos os drivers rodam isolados no **Espaço do Usuário** — fim das Telas Azuis causadas por drivers.
2. **Performance Tickless e Zero-Copy:**
   - **100% Orientado a Eventos:** Sem relógios periódicos acordando núcleos ociosos; resposta de clock em menos de 0,5 ms para eliminar engasgos (*stuttering*) em jogos.
   - **Zero-Copy Real:** SSD NVMe, RAM, placa de rede e GPU compartilham endereços físicos de memória via permissões (*Capabilities*), sem cópias intermediárias.
3. **Sistema Imutável e Auto-Reparável:**
   - Núcleo trancado em modo somente leitura (meta de **300 a 600 MB de RAM** em repouso) com restauração instantânea (~1,5s).
   - **Auto-reparação "de carona":** Verificação matemática **BLAKE3** no momento da leitura + paridade local **Reed-Solomon** para reconstruir blocos corrompidos mesmo offline.
4. **Barramento Semântico Nativo (MCP) e Segurança por Capacidades:**
   - Todo aplicativo nasce isolado sem acesso aos seus arquivos.
   - Qualquer IA (local ou na nuvem) pode automatizar tarefas no sistema usando **chaves temporárias de 30 segundos** restritas a pastas específicas e com confirmação visual.
5. **Compositor Vulkan e Compatibilidade Modular:**
   - Interface desenhada direto na GPU via **Vulkan** (120/240 FPS até em gráficos integrados e pronta para VR/AR via OpenXR no futuro).
   - Foco nativo em motores modernos (`Vulkan`, `WebGPU`, `Chromium/Servo`), deixando a compatibilidade com `.exe` de Windows isolada como um plugin opcional e descartável (`JIT + Cache` + `DXVK`).

---

## Roadmap

- [ ] **Marco 1 (Atual):** Bootloader UEFI em Zig + HAL `x86_64` + Microkernel Rust `#![no_std]` dando boot no QEMU (`OVMF`) com saída serial, alocador de memória física, interrupções e console gráfico inicial.
- [ ] **Marco 2:** Escalonador *Tickless* multi-core (SMP), IPC *Zero-Copy*, tokens de *Capabilities* e validação da interface HAL para `aarch64` e `riscv64`.
- [ ] **Marco 3:** Driver PCIe/NVMe em espaço do usuário, sistema de arquivos auto-reparável (BLAKE3 + Reed-Solomon) e snapshots rápidos.
- [ ] **Marco 4:** Barramento nativo MCP + Compositor gráfico Vulkan + gerenciador de janelas básico.

---

*Versão em Inglês: [README.md](README.md)*
