<p align="center">
  <img width="100%" src="./perfil-animado.svg" alt="Ana Bastos, de Brasília. Infraestrutura de TI, Microsoft 365 e segurança na nuvem. Um gatinho trabalha no terminal, enquanto o outro dorme sobre os servidores.">
</p>

<div align="center">

**[LinkedIn](https://www.linkedin.com/in/ana-beatriz-gon%C3%A7alves-bastos/)**　 · 　[Projetos](#projetos)　 · 　[Trajetória](#trajetória)　 · 　[Formação](#formação)

</div>

# Oi, eu sou a Ana Beatriz Gonçalves Bastos 🐾

Quando alguém me diz que “não consegue acessar”, minha primeira pergunta é se o problema acompanha a pessoa, o computador ou a rede. Foi assim, investigando chamados no suporte, que comecei a me interessar por **identidade e segurança na nuvem**.

Hoje faço estágio na equipe de Infraestrutura e Segurança da **CAST**. Apoio a administração do **Microsoft 365**, investigo falhas de VPN e escrevo procedimentos para a equipe. Busco oportunidades em infraestrutura, serviços Microsoft e segurança defensiva.

<img width="100%" src="./rede.svg" alt="Suporte com Microsoft 365, Active Directory e VPN. Laboratório com RHEL, KVM, Cockpit e SELinux. Estudos de Azure, AWS e identidade.">

## Projetos

| Projeto | O que vale observar |
| --- | --- |
| ☁️ **[Arquitetura AWS para farmácias](https://github.com/Ana-Bastoss/aws-arquitetura-farmacias)** | Como separar a consulta de estoque, a aplicação e o banco de dados usando Amplify, EC2 e RDS em um estudo de caso. |
| 📡 **[Conectividade com Python e ICMP](https://github.com/Ana-Bastoss/conectividade-icmp-python)** | Por que ver todos os nomes no terminal não prova que todos foram testados. Na versão em lote, a chamada de rede acontece depois do laço. |
| 🧵 **[Dados judiciais em paralelo](https://github.com/Ana-Bastoss/dados-judiciais-concorrencia)** | Comparei duas implementações em Python. Com 205.122 registros, a concatenação ficou cerca de 23% mais rápida. O agrupamento por município demorou mais. |
| 📊 **[Risco de crédito](https://github.com/Ana-Bastoss/analise-risco-credito)** | No trabalho em grupo, desenvolvi o score exploratório e analisei valores atípicos em faturas pelo intervalo interquartil. |

<details>
<summary><strong>Em que etapa valeu a pena usar threads?</strong></summary>

Na medição do projeto, cada etapa respondeu de um jeito.

| Operação | Sequencial | Com threads |
| --- | ---: | ---: |
| Concatenação | 2,3497 s | 1,8108 s |
| Resumo por município | 0,3804 s | 0,4265 s |

Antes de repetir a medição em outra máquina, eu conferiria se as tabelas das duas versões têm o mesmo conteúdo. A ordem dos registros pode mudar entre execuções.

</details>

<details>
<summary><strong>Outros exercícios em C e Java</strong></summary>

- [Analisador de MicroPascal](https://github.com/Ana-Bastoss/micropascal-analisador-c) · Projeto em equipe sobre reconhecimento de tokens, localização de erros e construção de árvores sintáticas.
- [Sudoku no terminal](https://github.com/Ana-Bastoss/sudoku-java-cli) · Validação de jogadas, preservação das pistas e resolução do tabuleiro em Java.

</details>

## Um minuto de segurança

**Se duas contas conseguem entrar no sistema, as duas podem abrir o mesmo arquivo?**

<img src="./fluxo-defensivo.svg" width="100%" alt="Simulação de autorização. A conta A tem permissão para ler o arquivo na nuvem. A conta B não tem a permissão e recebe uma negativa.">

<details>
<summary><strong>Como eu investigaria o acesso negado</strong></summary>

A autenticação confirma a identidade. A autorização determina se aquela conta pode ler o arquivo. Neste exemplo, eu verificaria as permissões da conta e de seus grupos, registraria o horário e o recurso solicitado e procuraria eventos relacionados. Uma tentativa negada, sozinha, não diz o que aconteceu nas outras sessões.

</details>

## Trajetória

**2026 – atual · CAST · Estágio em Infraestrutura e Segurança**  
Além do suporte ao Microsoft 365, à VPN e às estações de trabalho, reuni incidentes recorrentes de hardware em notebooks em um relatório técnico para a coordenação.

**2024 – 2026 · Central IT · Jovem aprendiz → Técnica de Suporte N1**  
Comecei registrando chamados e fui efetivada no suporte. Atendi dúvidas sobre contas, máquinas virtuais e conectividade e apoiei a equipe com Windows Server, Active Directory e Azure.

**Em laboratório**  
Configurei máquinas virtuais com KVM e Virt-Manager em Red Hat Enterprise Linux 8.1 e 8.10. Documentei a administração pelo Cockpit e o papel das políticas do SELinux.

## Formação

- **Ciência da Computação** na Universidade Católica de Brasília, com conclusão prevista para 2027. Técnica em Redes de Computadores pelo SESI/SENAI desde 2023.
- **ITIL® Foundation** pela PeopleCert e **ISO/IEC 20000 IT Service Management Associate** pela SkillFront.
- Cursos de **Introdução às Redes**, **Network Security** e **Defesa de Rede** pela Cisco Networking Academy.

Na Semana de Inovação da Enap, preparei as salas e dei suporte aos instrutores. Também participei da mentoria **Elas na IA** e da equipe que conquistou o **2º lugar no Hackathon Brasília Mais TI** com o Lumi, uma proposta de aplicativo para consultar históricos de saúde.

---

Fora do terminal, gosto de gatos e de aprender idiomas. Podemos conversar em português ou inglês. **[Fale comigo no LinkedIn ↗](https://www.linkedin.com/in/ana-beatriz-gon%C3%A7alves-bastos/)**
