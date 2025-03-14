[TOC]

# Sesjon 1
## Oppgave

### Bruk https://gitlab.com/gitlab-org/api/client-go til å på gitlab.com:
- Les eksisterende prosjekt
- Opprette et gitlab-prosjekt
- Oppdater prosjektets description
- Slett prosjektet


### Referanser:
- https://gitlab.com/gitlab-org/api/client-go/-/blob/main/projects.go?ref_type=heads
- https://gitlab.com/gitlab-org/api/client-go/-/blob/main/projects_test.go?ref_type=heads
- https://gitlab.com/gitlab-org/api/client-go/-/blob/main/examples/projects.go?ref_type=heads

### Hint
<details>
<summary>

Oppsett av go og enkel kodesnutt som leser innlogget bruker

</summary>

```
mkdir tmp
cd tmp
go mod init abc
```

Lag et token med API-tilgang: https://gitlab.com/-/user_settings/personal_access_tokens

main.go
```go
package main

import (
	"log"

	gitlab "gitlab.com/gitlab-org/api/client-go"
)

func main() {
	token := "glpat-pVns-mylittletoken" // bytt ut token!
	client, err := gitlab.NewClient(token)
	if err != nil {
		log.Fatalf("Failed to create client: %v", err)
	}
	users, _, err := client.Users.CurrentUser()
	if err != nil {
		log.Fatalf("Failed to list users: %v ", err)
	}
	log.Printf("User: %+v", users)
}
```

`go mod tidy`
`go run .`

</details>


<details>
<summary>

Eksempel på å lese eksisterende prosjekt

</summary>

Lag et token med API-tilgang: https://gitlab.com/-/user_settings/personal_access_tokens

main.go
```go
package main

import (
	"log"

	gitlab "gitlab.com/gitlab-org/api/client-go"
)

type app struct {
	client *gitlab.Client
}

func main() {
	token := "glpat-AwmWbBWdqb6jyvx1wnX2" // bytt ut token!
	client, err := gitlab.NewClient(token)
	if err != nil {
		log.Fatalf("Failed to create client: %v", err)
	}

	// Initierer en struct og setter client
	// & brukes til å lage en pointer til en struct instance 🤯
	// det vil si at variabelen "app" holder en 'memory address' til structen, dvs en referense som peker til
	// hvor i minnet structen ligger
	app := &app{
		client: client,
	}

	// Bruk methoden ReadProject som vi definerer nedenfor til å lese et prosjekt basert på path
	// Siden vi er innlogget på gitlab.com hentes http://gitlab.com/gitlab-org/api/client-go prosjektet
	project, err := app.ReadProject("gitlab-org/api/client-go") //
	if err != nil {
		log.Fatal(err)
	}
	log.Printf("%+v", project)
}

// Returner en pointer til en gitlab.Project
// Lagere en methode på strukcten "app" slik at vi har client tilgjengelig
func (a *app) ReadProject(projectPath string) (*gitlab.Project, error) {
	project, _, err := a.client.Projects.GetProject(projectPath, nil)
	if err != nil {
		return nil, err
	}
	return project, nil
}
```

`go mod tidy`
`go run .`

</details>
