# Esta página é para mostrar o json para executar uma lista de comando de diversas sondas:

Metódo: PUT
Path:'/mars-discovery/plateau/{plateauName}/probe'

Exemplo de Json
`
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
]`