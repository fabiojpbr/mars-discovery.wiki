## Esta página é para mostrar json dos serviços que executam os comandos das Sondas

### Serviço para executar uma sequencia de comandos de várias sondas

Método: PUT

Path:/mars-discovery/plateau/{plateauName}/probe

Exemplo de Json

```json
[  
   {  
      "probeName":{  
         "id":"Spirit"
      },
      "commands":[  
         "R"
      ]
   },
   {  
      "probeName":{  
         "id":"string2"
      },
      "commands":[  
         "M",
         "M"
      ]
   },
   {  
      "probeName":{  
         "id":"string3"
      },
      "commands":[  
         "M",
         "M"
      ]
   }
]
```


### Serviço para executar uma sequencia de comandos de uma Sonda

Método: PUT

Path:/mars-discovery/plateau/{plateauName}/probe/{probeName}

Exemplo de Json
```json
[  
   "M",
   "M"
]
```