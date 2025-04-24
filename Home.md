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
	token := "glpat-mylittletoken" // bytt ut token!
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


# Sesjon 2 - Terraform Plugin Framework
Hashcorp har sin egen tutorial for opprettelse av egen provider [Implement a provider with the Terraform Plugin Framework](https://developer.hashicorp.com/terraform/tutorials/providers-plugin-framework/providers-plugin-framework-provider)
Anbefaler å lese noe av den dokumentasjonen. De to første sidene handler mest om boilerplate-kode som dere ikke trenger å sette opp om dere ikke vil. Den tredje siden (https://developer.hashicorp.com/terraform/tutorials/providers-plugin-framework/providers-plugin-framework-data-source-read) bør leses igjennom.

## Felles Oppsett
Lag en ny fil `~/.terraformrc` og legg inn overskriving av terraform provider slik at vi bruker lokal versjon og ikke forsøker å hente fra nett.
```bash
provider_installation {

  dev_overrides {
      "custom/gitlab" = "/Users/$USER/go/bin"
  }

  # For all other providers, install them directly from their origin provider
  # registries as normal. If you omit this, Terraform will _only_ use
  # the dev_overrides block, and so no other providers will be available.
  direct {}
}

```

## Oppgave
- Lag en data source for å lese eksisterende gitlab prosjekt. 
- Trenger bare å lese ID og `description`, dvs en forenklet versjon av https://registry.terraform.io/providers/gitlabhq/gitlab/latest/docs/data-sources/project
- Når du er ferdig kjør `go install .` i root-mappe. Dette installer `terraform-provider-gitlab` under `/Users/$USER/go/bin`
- Lag en terraform-fil under `examples/data-sources/project` 
Denne terraform-koden skal kunne kjøre:
```hcl
terraform {
  required_providers {
    gitlab = {
      source = "custom/gitlab"
    }
  }
}

provider "gitlab" {
  token = "glpat-mylittletoken" // BYTT MEG ELLER BRUK GITLAB_TOKEN miljø-variabel
}

data "gitlab_project" "this" {
  path_with_namespace = "gitlab-org/api/client-go"
}

output "project" {
  value = data.gitlab_project.this
}

```

### Vanskelighetsgrad: jeg vil gjøre alt selv
Klone scaffolding framework 
```
git clone https://github.com/hashicorp/terraform-provider-scaffolding-framework
mv terraform-provider-scaffolding-framework terraform-provider-gitlab
go mod edit -module terraform-provider-gitlab
go mod tidy
```

### Vanskelighetsgrad: jeg vil ha rammeverket satt opp slik at jeg kan fokusere på selve dataressursen
Start med https://github.com/andreaswwilson/terraform-provider-gitlab/tree/01-01

### Vanskelighetsgrad: jeg vil ha et fungerende eksempel med en data source som jeg kan bruke som referanse til å lage min egen data source
Start med https://github.com/andreaswwilson/terraform-provider-gitlab/tree/01-02

Lag ny fil `internal/provider/project_data_source.go` basert på `current_user_data_source.go`.
Modifiser og legg til den nye data source i `internal/provider/provider.go` under `DataSources` rundt linje 118.

For å teste koden kjører du `go install .` i root-mappe. Så navigerer du til `examples/data-sources/project/main.tf`, oppdaterer token og kjører `terraform plan`

# Sesjon 3
## Oppgave
Lag en gitlab project ressurs:
1) Implementer Create 
Slik at du kan kjøre terraform apply og opprette et prosjekt.
2) Implementer Read
Slik at du kan kjøre terraform apply flere ganger etter hverandre.
3) Implementer Delete
Slik at du kan kjøre terraform apply -destroy

4) Optional: implementer Update

Hint:
Kopier https://github.com/hashicorp/terraform-provider-scaffolding-framework/blob/main/internal/provider/example_resource.go og jobb deg nedover. 



