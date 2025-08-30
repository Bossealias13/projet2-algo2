ALGORITHME SommeElementsDistincts

VARIABLES
    ensemble1: TABLEAU D'ENTIERS
    ensemble2: TABLEAU D'ENTIERS
    somme_distincte: ENTIER

// --- FONCTION UTILITAIRE ---
// Rôle : Vérifie si un élément est présent dans un tableau.
FONCTION element_existe(tableau_a_chercher: TABLEAU D'ENTIERS, element_a_trouver: ENTIER) : BOOLEEN
    DEBUT
        POUR chaque valeur DANS tableau_a_chercher FAIRE
            SI valeur = element_a_trouver ALORS
                RETOURNER VRAI
            FIN_SI
        FIN_POUR
        RETOURNER FAUX
    FIN

// --- PROCÉDURE PRINCIPALE ---
PROCEDURE calculer_somme_distincte()
    DEBUT
        // Initialisation des données
        ensemble1 := [3, 1, 7, 9]
        ensemble2 := [2, 4, 1, 9, 3]
        somme_distincte := 0

        // Compare chaque élément du premier ensemble avec le second
        POUR chaque element1 DANS ensemble1 FAIRE
            SI NON element_existe(ensemble2, element1) ALORS
                somme_distincte := somme_distincte + element1
            FIN_SI
        FIN_POUR

        // Fait l'inverse pour le second ensemble
        POUR chaque element2 DANS ensemble2 FAIRE
            SI NON element_existe(ensemble1, element2) ALORS
                somme_distincte := somme_distincte + element2
            FIN_SI
        FIN_POUR

        // Afficher le résultat
        AFFICHER "La somme des éléments distincts est : ", somme_distincte
    FIN

// --- Point d'entrée du programme ---
DEBUT_PROGRAMME
    calculer_somme_distincte()
FIN_PROGRAMME
