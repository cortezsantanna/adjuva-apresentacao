# Adjuva

**A consulta vira prontuário. O tempo volta para o paciente.**

O Adjuva é um sistema de prontuário e gestão para médicos que atendem em consultório próprio. Ele transcreve a consulta e redige prontuário, receita e pedidos. O médico revisa, corrige e assina.

Site: [adjuva.tech](https://adjuva.tech)

> Este repositório é uma apresentação do projeto. O código-fonte é privado. Todos os pacientes que aparecem nas telas são fictícios.

![Página inicial do Adjuva](telas/site.png)

## O problema

Boa parte do dia do médico vai para digitar: prontuário, atestado, pedido de exame, guia de convênio. O Adjuva nasceu dentro de um consultório de ortopedia para reduzir esse trabalho.

## O que ele faz

- **Consulta:** grava, transcreve e gera o rascunho dos documentos, com modelos por especialidade.
- **Agenda:** mostra a fila do dia, os próximos atendimentos e as pendências.
- **Pacientes:** reúne ficha, histórico, anexos e busca nos prontuários.
- **Convênios e cirurgia:** prepara pedidos cirúrgicos, guias e listas de materiais.
- **Acompanhamento:** organiza cada paciente por etapa, da indicação ao pós-operatório.
- **Guia do paciente:** gera um PDF em linguagem simples com o que foi conversado na consulta.
- **Reuniões:** produz ata, decisões e lista de tarefas.

## Telas

### Agenda do dia
![Agenda do dia com a fila de pacientes fictícios](telas/hoje.png)

### Atendimento
![Tela de gravação e transcrição da consulta](telas/atendimento.png)

### Prontuário para revisão
![Prontuário de um caso fictício, aberto para edição](telas/prontuario.png)

### Acompanhamento cirúrgico
![Funil de acompanhamento com pacientes fictícios](telas/acompanhamento.png)

## Princípios

- A IA redige o rascunho. A decisão clínica e a assinatura são sempre do médico.
- O que não foi dito na consulta não deve ser inventado no documento.
- O uso de IA fica registrado no sistema.

## Tecnologia

| Camada | Ferramentas |
|---|---|
| Servidor | Python, Flask, SQLite |
| Interface | HTML, CSS e JavaScript, instalável como aplicativo (PWA) |
| Redação e leitura de documentos | Claude (Anthropic) |
| Transcrição | Deepgram e Whisper |
| Documentos | PDF com assinatura digital em nuvem |
| Pagamentos | Stripe |

## Autor

**João Paulo Cortez**, ortopedista e fundador do Adjuva. Cirurgia do joelho e traumatologia esportiva.

MÉDICO | CRM-CE 25432 | CRM-SP 165876

---

**In English:** Adjuva is an AI clinical assistant for Brazilian physicians. It turns the visit into a draft chart, prescriptions and orders for the doctor to review and sign. The source code is private, and every patient shown here is fictitious.

© 2026 Adjuva. Todos os direitos reservados.
