## Configuration

[Voici les fichiers de configuration à modifier](https://github.com/Robin-gielen/AdminSys2TI-Groupe11/tree/master/VOIP)

Pour l'ajout/suppression d'un utilisateur, référencez-vous au fichier users.conf

## Dial Plan

<table>
    <thead>
        <tr>
            <th>Services/Personnels</th>
            <th align="center">Numéro</th>
            <th>utilité</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Directeur</th>
            <td align="center">100</td>
            <td> Il peut joindre l'intérieur et l'extérieur. Il ne peut être joignable que par le secretaire.</td>
        </tr>
        <tr>
            <th>Secretaire</th>
            <td align="center">110</td>
            <td> Peut joindre n'importe qui. Les appels vers le directeur transitent par le secretaire.</td>
        </tr>
        <tr>
            <th>Comptables</th>
            <td align="center"></td>
            <td>Ils se trouvent à 2 endroits différents. Ils peuvent appeler l'exterieur et l'interieur sauf le directeur. L'appel se fait sur les 2 lignes, le 1er qui décroche a l'appel.</td>
        </tr>
        <tr>
            <td>Comptable Bureau</td>
            <td align="center">200</td>
        </tr>
        <tr>
            <td></td>
            <td align="center">201</td>
        </tr>
        <tr>
            <td></td>
            <td align="center">202</td>
        </tr>
        <tr>
            <th>Commerciaux</th>
            <td align="center"></td>
            <td> Peuvent joindre l'exterieur et l'interieur sauf le directeur.</td>
        </tr>
        <tr>
            <td></td>
            <td align="center">300</td>
        </tr>
        <tr>
            <td></td>
            <td align="center">301</td>
        </tr>
        <tr>
            <th>Ouvrier</th>
            <td align="center">400</td>
            <td> Poste fixe pour appeler en interne sauf le directeur </td>
        </tr>
    </tbody>
</table>