
# Trabalho — Banco de Dados Orientado a Documentos com MongoDB
## Sistema de Gestão de Clínica Veterinária

**Aluno:** Ariel Ladislau Reises  
**Curso:** Ciência de Dados  
**Disciplina:** Banco de Dados Orientado a Documentos com MongoDB  
**Data:** 13/05/2026

---

# 1. Descrição do Sistema

O sistema desenvolvido representa uma clínica veterinária que realiza o gerenciamento de:

- Clientes;
- Animais;
- Veterinários;
- Atendimentos;
- Vacinas;
- Medicamentos.

O objetivo é centralizar os dados em um banco orientado a documentos utilizando MongoDB, permitindo consultas rápidas, flexibilidade estrutural e facilidade na manipulação dos dados.

---

# 2. Modelagem das Coleções

## Coleções criadas

| Coleção | Função |
|---|---|
| clientes | Armazena dados dos responsáveis pelos animais |
| animais | Guarda informações dos pets |
| veterinarios | Contém dados dos profissionais da clínica |
| atendimentos | Registra consultas, diagnósticos e medicamentos |

---

# 3. Estrutura e Decisões de Modelagem

## Documentos Embutidos

Foram utilizados documentos embutidos para:

- Endereço do cliente;
- Histórico de vacinas;
- Medicamentos utilizados no atendimento.

### Justificativa

Esses dados possuem forte relação com o documento principal e normalmente são acessados juntos.

---

## Referências

Foram utilizadas referências entre:

- animal → cliente;
- atendimento → animal;
- atendimento → veterinário.

### Justificativa

Essas entidades possuem relacionamento reutilizável e podem crescer bastante ao longo do tempo.

---

# 4. Criação do Banco e Coleções

```javascript
use clinica_veterinaria;

db.createCollection("clientes");
db.createCollection("animais");
db.createCollection("veterinarios");
db.createCollection("atendimentos");
```

---

# 5. Inserção de Dados

## Clientes

```javascript
db.clientes.insertMany([
{
    _id: 1,
    nome: "Carlos Silva",
    telefone: "(11) 99999-1111",
    email: "carlos@email.com",
    endereco: {
        rua: "Rua das Flores",
        numero: 120,
        cidade: "Jundiaí",
        estado: "SP"
    }
},
{
    _id: 2,
    nome: "Fernanda Oliveira",
    telefone: "(11) 98888-2222",
    email: "fernanda@email.com",
    endereco: {
        rua: "Av. Central",
        numero: 300,
        cidade: "Campinas",
        estado: "SP"
    }
},
{
    _id: 3,
    nome: "Ricardo Almeida",
    telefone: "(11) 97777-3333",
    email: "ricardo@email.com",
    endereco: {
        rua: "Rua Azul",
        numero: 45,
        cidade: "Vinhedo",
        estado: "SP"
    }
},
{
    _id: 4,
    nome: "Juliana Costa",
    telefone: "(11) 96666-4444",
    email: "juliana@email.com",
    endereco: {
        rua: "Rua Verde",
        numero: 88,
        cidade: "Itupeva",
        estado: "SP"
    }
},
{
    _id: 5,
    nome: "Marcos Pereira",
    telefone: "(11) 95555-5555",
    email: "marcos@email.com",
    endereco: {
        rua: "Rua Brasil",
        numero: 10,
        cidade: "São Paulo",
        estado: "SP"
    }
}
]);
```

---

## Animais

```javascript
db.animais.insertMany([
{
    _id: 101,
    nome: "Thor",
    especie: "Cachorro",
    raca: "Labrador",
    idade: 5,
    peso: 28.5,
    cliente_id: 1,
    vacinas: [
        { nome: "Antirrábica", data: "2026-01-10" },
        { nome: "V10", data: "2026-02-15" }
    ]
},
{
    _id: 102,
    nome: "Mia",
    especie: "Gato",
    raca: "Siamês",
    idade: 3,
    peso: 4.2,
    cliente_id: 2,
    vacinas: [
        { nome: "Tríplice Felina", data: "2026-03-20" }
    ]
},
{
    _id: 103,
    nome: "Bob",
    especie: "Cachorro",
    raca: "Poodle",
    idade: 7,
    peso: 12.0,
    cliente_id: 3,
    vacinas: []
},
{
    _id: 104,
    nome: "Luna",
    especie: "Gato",
    raca: "Persa",
    idade: 2,
    peso: 3.5,
    cliente_id: 4,
    vacinas: []
},
{
    _id: 105,
    nome: "Rex",
    especie: "Cachorro",
    raca: "Pastor Alemão",
    idade: 6,
    peso: 35.0,
    cliente_id: 5,
    vacinas: []
},
{
    _id: 106,
    nome: "Nina",
    especie: "Cachorro",
    raca: "Bulldog",
    idade: 4,
    peso: 20.0,
    cliente_id: 1,
    vacinas: []
},
{
    _id: 107,
    nome: "Mel",
    especie: "Coelho",
    raca: "Mini Lop",
    idade: 1,
    peso: 1.5,
    cliente_id: 2,
    vacinas: []
},
{
    _id: 108,
    nome: "Fred",
    especie: "Papagaio",
    raca: "Amazona",
    idade: 8,
    peso: 0.9,
    cliente_id: 3,
    vacinas: []
}
]);
```

---

## Veterinários

```javascript
db.veterinarios.insertMany([
{
    _id: 201,
    nome: "Dr. André Lima",
    especialidade: "Clínico Geral",
    crmv: "CRMV-SP 12345"
},
{
    _id: 202,
    nome: "Dra. Camila Rocha",
    especialidade: "Dermatologia",
    crmv: "CRMV-SP 54321"
},
{
    _id: 203,
    nome: "Dr. Felipe Santos",
    especialidade: "Cirurgia",
    crmv: "CRMV-SP 67890"
}
]);
```

---

## Atendimentos

```javascript
db.atendimentos.insertMany([
{
    _id: 301,
    data: "2026-05-01",
    motivo: "Consulta de rotina",
    diagnostico: "Animal saudável",
    valor: 150,
    animal_id: 101,
    veterinario_id: 201,
    medicamentos: [
        { nome: "Vitamina Pet", dosagem: "5ml" }
    ]
},
{
    _id: 302,
    data: "2026-05-02",
    motivo: "Alergia",
    diagnostico: "Dermatite",
    valor: 220,
    animal_id: 102,
    veterinario_id: 202,
    medicamentos: [
        { nome: "Antialérgico", dosagem: "2 comprimidos" }
    ]
},
{
    _id: 303,
    data: "2026-05-03",
    motivo: "Febre",
    diagnostico: "Infecção leve",
    valor: 180,
    animal_id: 103,
    veterinario_id: 201,
    medicamentos: [
        { nome: "Antibiótico", dosagem: "1 comprimido" }
    ]
},
{
    _id: 304,
    data: "2026-05-04",
    motivo: "Vacinação",
    diagnostico: "Aplicação de vacina",
    valor: 120,
    animal_id: 104,
    veterinario_id: 201,
    medicamentos: []
},
{
    _id: 305,
    data: "2026-05-05",
    motivo: "Cirurgia",
    diagnostico: "Procedimento cirúrgico",
    valor: 1200,
    animal_id: 105,
    veterinario_id: 203,
    medicamentos: [
        { nome: "Anestésico", dosagem: "10ml" }
    ]
},
{
    _id: 306,
    data: "2026-05-06",
    motivo: "Check-up",
    diagnostico: "Saudável",
    valor: 140,
    animal_id: 106,
    veterinario_id: 201,
    medicamentos: []
},
{
    _id: 307,
    data: "2026-05-07",
    motivo: "Ferimento",
    diagnostico: "Corte superficial",
    valor: 200,
    animal_id: 107,
    veterinario_id: 203,
    medicamentos: [
        { nome: "Pomada", dosagem: "Aplicar 2x ao dia" }
    ]
},
{
    _id: 308,
    data: "2026-05-08",
    motivo: "Consulta",
    diagnostico: "Observação",
    valor: 130,
    animal_id: 108,
    veterinario_id: 201,
    medicamentos: []
},
{
    _id: 309,
    data: "2026-05-09",
    motivo: "Exame",
    diagnostico: "Exame preventivo",
    valor: 170,
    animal_id: 101,
    veterinario_id: 202,
    medicamentos: []
},
{
    _id: 310,
    data: "2026-05-10",
    motivo: "Retorno",
    diagnostico: "Recuperação boa",
    valor: 100,
    animal_id: 105,
    veterinario_id: 203,
    medicamentos: []
}
]);
```

---

# 6. Consultas com find()

## Listagem geral

```javascript
db.animais.find();
```

---

## Busca por espécie

```javascript
db.animais.find({ especie: "Cachorro" });
```

---

## Operador de comparação

```javascript
db.animais.find({ peso: { $gt: 20 } });
```

---

## Consulta em documento embutido

```javascript
db.clientes.find({ "endereco.cidade": "Jundiaí" });
```

---

## Consulta em arrays

```javascript
db.animais.find({ "vacinas.nome": "Antirrábica" });
```

---

## Projeção de campos

```javascript
db.animais.find(
    {},
    { nome: 1, especie: 1, _id: 0 }
);
```

---

# 7. Atualizações e Remoções

## Atualização simples

```javascript
db.animais.updateOne(
    { nome: "Thor" },
    { $set: { peso: 30 } }
);
```

---

## Atualização de campo interno

```javascript
db.clientes.updateOne(
    { nome: "Carlos Silva" },
    { $set: { "endereco.cidade": "Campinas" } }
);
```

---

## Inserção em array

```javascript
db.animais.updateOne(
    { nome: "Bob" },
    {
        $push: {
            vacinas: {
                nome: "V8",
                data: "2026-05-11"
            }
        }
    }
);
```

---

## Remoção

```javascript
db.atendimentos.deleteOne({ _id: 308 });
```

---

# 8. Consultas com aggregate()

## Quantidade de animais por espécie

```javascript
db.animais.aggregate([
{
    $group: {
        _id: "$especie",
        quantidade: { $sum: 1 }
    }
}
]);
```

---

## Média de valores dos atendimentos

```javascript
db.atendimentos.aggregate([
{
    $group: {
        _id: null,
        media: { $avg: "$valor" }
    }
}
]);
```

---

## Soma total faturada

```javascript
db.atendimentos.aggregate([
{
    $group: {
        _id: null,
        total: { $sum: "$valor" }
    }
}
]);
```

---

## Projeção com aggregate

```javascript
db.animais.aggregate([
{
    $project: {
        _id: 0,
        nome: 1,
        especie: 1,
        peso: 1
    }
}
]);
```

---

## Uso de referência com $lookup

```javascript
db.atendimentos.aggregate([
{
    $lookup: {
        from: "veterinarios",
        localField: "veterinario_id",
        foreignField: "_id",
        as: "dados_veterinario"
    }
}
]);
```

---

# 9. Respostas Conceituais

## Quais coleções foram criadas e qual a função de cada uma?

Foram criadas as coleções clientes, animais, veterinarios e atendimentos. Cada uma representa uma entidade principal do sistema.

---

## Onde foram utilizados documentos embutidos?

Nos endereços dos clientes, vacinas dos animais e medicamentos dos atendimentos.

---

## Onde foram utilizadas referências?

Nas relações entre animais e clientes, além dos atendimentos com animais e veterinários.

---

## Por que determinadas informações foram embutidas?

Porque são informações acessadas frequentemente junto ao documento principal.

---

## Por que determinadas informações foram referenciadas?

Para evitar duplicação excessiva e permitir reutilização dos dados.

---

## Diferença entre find() e aggregate()

O find() é utilizado para consultas simples e rápidas. O aggregate() permite operações avançadas, como agrupamentos, médias e junções.

---

## Em quais situações o modelo orientado a documentos facilitou a organização?

Na flexibilidade para armazenar arrays, documentos internos e estruturas diferentes sem necessidade de tabelas rígidas.

---

## Quais cuidados devem ser tomados?

Evitar duplicação excessiva, manter consistência nas referências e padronizar estruturas dos documentos.

---

# 10. Conclusão

O MongoDB demonstrou ser eficiente para modelagem de sistemas flexíveis, principalmente em cenários com documentos complexos e relacionamentos variados.

O uso de arrays, documentos embutidos e referências permitiu representar o funcionamento da clínica veterinária de forma organizada e escalável.

