# Přehled testů

| Předmět testování     | DB  | GET  | POST  | PUT  | DELETE  |  Výsledek testu  | 
| -------- | ------- | --------  | --------  | --------  | --------  | --------  |
| Rozdílné názvy atributu | id | id  | id  | id  |   | Passed  |
| Rozdílné názvy atributu | first_name | firstName  | firstName  | firstName  |   | Failed  |
| Rozdílné názvy atributu | last_name | lastName  | lastName  | lastName  |   | Failed  |
| Rozdílné názvy atributu | email | email  | email  | email  |   | Passed  |
| Rozdílné názvy atributu | is_eu_citizen | isEuCitizen  | isEuCitizen  | isEuCitizen  |   | Failed  |
| Rozdílné názvy atributu | zip_code | {chybí}  | {chybí}   | {chybí}   |   | Failed  |
| Rozdílné názvy atributu | number_of_failed_studies | numberOfFailedStudies  | numberOfFailedStudies   | numberOfFailedStudies   |   | Failed  |
| Prázdná hodnota (NULL) | (NULL) | (NULL)  |    |   |   | Passed  |
| Nevyplněná hodnota ('') | ('') | ('')  |    |   |   | Passed  |
| Musí email obsahovat @? | Nemusí | Nemusí  |    |   |   | Passed  |
| Může email začínat @? | Může | Může  |    |   |   | Passed  |
| Může email končit @? | Může | Může  |    |   |   | Passed  |
| Speciální znaky ?;(){}\?:_!/>$ß¤×÷¨+-¸ {tabulátor} {ASCII 9} {ASCII 32-39} {ASCII 94-96}| V Pořádku | V Pořádku  |  V Pořádku  | V Pořádku  |   | Passed  |
| Přehlasovaná písmena " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ" | V Pořádku | V Pořádku | V Pořádku   | V Pořádku  |   | Passed  |
| Konzistence dat | V Pořádku | V Pořádku  | lastName převádí na velká písmena   |  V Pořádku |   | Failed  |
| Nevalidní datové tepy |  |   | "isEuCitizen" je možné zadat jako 1 nebo 0  |  |   | Failed  |
| Atribut numberOfFailedStudies lze zadat jako integer |  |   | Neakceptuje velmi malé hodnoty typu Float (Double)  |  |   | Passed  |
| Atribut numberOfFailedStudies lze zadat jako Boolean |  |   | Lze zadat True nebo False  |  |   | Failed  |
| Rozsah numberOfFailedStudies lze zadat (změnit) v rozmezí |  |   | 0 - 2147483647  | 0 - 2147483647  |   | Passed  |



