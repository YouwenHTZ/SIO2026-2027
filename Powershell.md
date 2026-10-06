# TP3 - Powershell niveau 2
## Script 1 (Recherche de dossier)
```powershell
<#------------------------------------------------------------------
Apprentissage PowerShell - Script n° 1
Fonction : Ce script cherche un fichier dans un dossier donné
Auteur YH – 28/09/2026
--------------------------------------------------------------------#>
$cherche = $args[0]
$dossier = $args[1]
$nbfichier = 0
Write-Output "Recherche du fichier $cherche dans le dossier $dossier"
Get-ChildItem -Path $dossier -ErrorAction SilentlyContinue -Recurse | `
    Where-Object {$_.Name -eq $cherche} | `
    forEach-Object {
        Write-host ("le fichier $cherche est dans "+$_.DirectoryName)
        $nbfichier++
    }
Write-Host -foregroundcolor yellow "le fichier $cherche est présent dans $nbfichier dossiers" 
```
## Script 2 (Calcule la taille d'un dossier/fichier)
```powershell
<#-------------------------------------------------------------------
Apprentissage PowerShell - Script n° 2
Auteur YH – 28/09/2026
---------------------------------------------------------------------#>
$dossier = $args[0]
Write-Host "calcul en cours sur $dossier"
Get-ChildItem -Path $dossier -Recurse -Force -ErrorAction SilentlyContinue | `
    Where-Object {$_PsisContainer -ne 0} | `
    Where-Object {$_.Length -gt 1MB} | `
    Measure-Object -property Length -Sum | `
        ForEach-Object {
        $total = $_.sum / 1MB
        write-host -foregroundColor yellow ("le dossier "+$dossier+" contient {0:#,##0.0} MB" -f $total)
 }
```
## Script 3 (Choisie la couleur du texte)
```powershell
<#-------------------------------------------------------------------
Apprentissage PowerShell - Script n° 3
Auteur YH – 28/09/2026
---------------------------------------------------------------------#>
$listeCouleurs = @("Black","DarkBlue","DarkGreen","DarkCyan","DarkRed","DarkMagenta","DarkYellow","Gray","DarkGray","Blue","Green","Cyan","Red","Magenta","Yellow","White")
$couleur = ""
while ($couleur -ne 'stop') {
    $invite = "saisissez une couleur"
    $couleur = Read-Host $invite
    $z = $listeCouleurs | where-object {$_ -match $couleur}
    if ($z -ne $null) {
        Write-Host -ForegroundColor $couleur ("vous avez demandé à écrire en "+$couleur)
    }
    else {
        write-host ("la couleur "+$couleur+" n'existe pas.")
    }
}
```
## Script 4 (Crée un dossier ou un sous dossier)
```powershell
<#-------------------------------------------------------------------
Apprentissage PowerShell - Script sodecaf.ps1
Auteur YH – 28/09/2026
---------------------------------------------------------------------#>
ipcsv ".\utilisateurs sodecaf.csv" -Delimiter ";" | foreach {
    $triGramme=$_.firstname.substring(0,1)+$_.lastname.substring(0,1)
    $triGramme = $triGramme + $_.lastname.substring($_.lastname.length-1,1)
    $trigramme = $triGramme.toUpper()
   
    $agence = $_.agency
    # chemin absolu du dossier de chaque utilisateur
    $dossier = "D:\"+$agence+"\fic_"+$triGramme

    if ((Test-Path -Path ("D:\"+$agence)) -eq $false) {
        New-Item -Path "D:\" -Name $agence -ItemType "Directory"
    }
    
   if ((Test-Path -Path ($dossier)) -eq $false) {
        New-Item -Path $dossier -ItemType "Directory"
    }

    $couleur = switch ($_.function) {
        "informatique" {"cyan"}
        "comptable" {"yellow"}
        "accueil" {"blue"}
        Default {"white"}
    }
    Write-Host -ForegroundColor $couleur ($_.firstname+" "+$_.lastname+" ("+$triGramme+") "+$_.phone1)
}
```
## Script 5 (Crée un serveur DHCP avec une étendue)
```powershell
<#-------------------------------------------------------------------
Apprentissage PowerShell - Script tp4-DHCP.ps1
Fonction : installation et configuration du service DHCP
Auteur YH – 28/09/2026
---------------------------------------------------------------------#>

$NomServeur = "srv-win-core1.sodecaf.local"
$AdresseServeur = "172.16.0.2"
$NomEtendue = "DHCP_sodecaf"
$IPDebut = "172.16.0.150"
$IPFin = "172.16.0.200"
$Masque = "255.255.255.0"
$IPPasserelle = "172.16.0.254"
$DNSPrimaire = "172.16.0.1"
$DNSSecondaire = "1.1.1.1"
$DuréeDeBail = "14400"
$AdresseReseau = "172.16.0.0"

# Installation de la fonctionnalité DHCP sur le serveur
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# Création d'un groupe de sécurité DHCP
Add-DhcpServerSecurityGroup

# Redémarrage du service DHCP
Restart-Service dhcpserver

# Autoriser le serveur DHCP dans l'annuaire
Add-DhcpServerInDC -DnsName $NomServeur -IPAddress $AdresseServeur

# Post-déploiement du service DHCP
Set-ItemProperty –Path registry::HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\ServerManager\Roles\12 –Name ConfigurationState –Value 2

# Effacer l'étendue si elle existe deja
if ((Get-DhcpServerv4Scope -ScopeId $AdresseReseau) -ne $null) {
    Remove-DhcpServerv4Scope -ScopeId $AdresseReseau -force
}

# Création d'une étendue
Add-DhcpServerv4Scope -Name $NomEtendue -StartRange $IPDebut -EndRange $IPFin -SubnetMask $Masque

# Ajout des options de l'etendue
Set-DhcpServerv4OptionDefinition -OptionId 6 -DefaultValue $IPPasserelle

# Ajout d'un DNS primaire, DNS Secondaire
Set-DhcpServerv4OptionDefinition -OptionId 6 -DefaultValue $DNSPrimaire,$DNSSecondaire

# Ajout de la durée du bail
Set-DhcpServerv4OptionValue -OptionId 51 -ScopeId $AdresseReseau -Value $DuréeDeBail

# Activation de l'étendue DHCP
Set-DhcpServerv4Scope -ScopeId $AdresseReseau -Name $NomEtendue -State Active

# Vérification des étendues configurées sur le serveur
Get-DhcpServerv4Scope -ScopeId $AdresseReseau
```
## Script 6 (Création de compte dans un AD)
```powershell
<#
fichier : TP5-script1-compteAD.ps1
Test de création de compte AD en powershell
#>

# Importer le module Active Directory
Import-Module ActiveDirectory

#New-ADOrganizationalUnit -Name "Employés" -Path "dc=sodecaf,dc=local"

New-ADUser -Name "Paul Bismuth" -GivenName Paul -Surname Bismuth `
  -SamAccountName pbismuth -UserPrincipalName pbismuth@sodecaf.local `
  -AccountPassword (Read-Host -AsSecureString "Mettez ici votre mot de passe") `
  -PassThru `
  -Path "ou=Employés,dc=sodecaf,dc=local" | Enable-ADAccount
```
## Script 7 : import d'utilisateurs à partir d'un scv + lecteur réseaux
```powershell
<#
fichier : TP5-script3-lecteurs.ps1
Import d'utilisateurs à partir d'un fichier csv
pour la création de comptes AD
Ajout des lecteurs réseaux
#>

# Importer le module Active Directory
Import-Module ActiveDirectory
# Importer le module NTFS Security
Import-Module NTFSSecurity

$data = "c:\data\"

# Import du fichier csv
$users = Import-Csv -Delimiter ";" -Path '.\utilisateurs sodecaf.csv'

# Fonction de test et de création d'UO
Function Creation-UO {
    param ($nomUO,$cheminUO)
    $chemin_complet = "ou=$nomUO,$cheminUO"
    if (-not(Get-ADOrganizationalUnit -Filter "DistinguishedName -eq '$chemin_complet'"))
    { New-ADOrganizationalUnit -Name $nomUO -Path $cheminUO -ProtectedFromAccidentalDeletion $false}   
    else { Write-Output "UO $nomUO déjà présente"}
}

# Fonction de création des groupes
Function Creation-Groupe {
    param ($nomGroupe,$cheminGroupe)
    if (-not(Get-ADGroup -Filter "Name -eq '$nomGroupe'"))
    { New-ADGroup -Name $nomGroupe -Path $cheminGroupe -GroupScope Global -GroupCategory Security}   
    else { Write-Output "Groupe $nomGroupe déjà présent"}
}

# Création des UO
Creation-UO -nomUO "Employés" -cheminUO "dc=sodecaf,dc=local"
Creation-UO -nomUO "Accueil" -cheminUO "ou=Employés,dc=sodecaf,dc=local"
Creation-UO -nomUO "Comptabilité" -cheminUO "ou=Employés,dc=sodecaf,dc=local"
Creation-UO -nomUO "Informatique" -cheminUO "ou=Employés,dc=sodecaf,dc=local"

# Création des groupes
Creation-Groupe -nomGroupe "Accueil" -cheminGroupe "ou=Accueil,ou=Employés,dc=sodecaf,dc=local"
Creation-Groupe -nomGroupe "Comptables" -cheminGroupe "ou=Comptabilité,ou=Employés,dc=sodecaf,dc=local"
Creation-Groupe -nomGroupe "Informaticiens" -cheminGroupe "ou=Informatique,ou=Employés,dc=sodecaf,dc=local"

# Création du dossier des données
if ((Test-Path $data) -eq $false) {
    New-Item $data -ItemType Directory
}

# Création des utilisateurs
foreach ($user in $users) {
    $nom = $user.lastname
    $prenom = $user.firstname
    $email = $user.$email
    $login = $prenom.substring(0,1)+$nom
    $login = $login.tolower()
    $password = "Btssio2017"
    $service = $user.Function

    Write-Output "$prenom $nom $login $password"

   switch ($service) {
    "ACCUEIL" { 
        $OU="ou=Accueil,ou=Employés,dc=sodecaf,dc=local"
        $groupe = "Accueil"    
    }
    "INFORMATIQUE" { 
        $OU="ou=Informatique,ou=Employés,dc=sodecaf,dc=local"
        $groupe = "Informaticiens"
    }
    "COMPTABLE" { 
        $OU="ou=Comptabilité,ou=Employés,dc=sodecaf,dc=local"
        $groupe = "Comptables"
     }
    Default { $OU="ou=Employés,dc=sodecaf,dc=local" }
   }

   if (Get-ADUser -Filter {SamAccountName -eq $login}) {
    Write-Output ("L'utilisateur $nom $prenom existe déjà")
   }
   else {
    New-ADUser -Name "$prenom $nom" `
    -GivenName $prenom `
    -Surname $nom `
    -SamAccountName $login `
    -UserPrincipalName $email `
    -AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force) `
    -PassThru `
    -Path $OU `
    -Enabled $true `
    -HomeDrive "U:" `
    -HomeDirectory "\\172.16.0.1\data\$login"
   }

   # Placement des utilisateurs dans les groupes
   Add-ADGroupMember -Identity $groupe -Members $login

   # Création des dossiers des utilisateurs
   if ((Test-Path ($data+$login)) -eq $false) {
        New-Item -ItemType Directory -Path $data$login
        Set-NTFSOwner -Path $data$login -Account "sodecaf.local\$login"
        Add-NTFSAccess -Path $data$login -Account "sodecaf.local\$login" -AccessRights FullControl
    }
    else { Write-Output ("Le dossier $login existe déjà")}
}
```
