// --- PROCÉDURE de calcul du produit scalaire ---
// ps est un paramètre de sortie (passage par référence)
PROCEDURE dot_product(v1: TABLEAU D'ENTIERS, v2: TABLEAU D'ENTIERS, VAR ps: ENTIER)
    VARIABLES
        i: ENTIER
    DEBUT
        ps := 0 // Initialise la variable de sortie
        POUR i DE 0 A LONGUEUR(v1) - 1 FAIRE
            ps := ps + (v1[i] * v2[i])
        FIN_POUR
    FIN

// --- PROGRAMME PRINCIPAL ---
DEBUT_PROGRAMME
    // Données d'exemple
    vecteurA1 := [2, 1, -4]
    vecteurB1 := [3, 2, 2]
    vecteurA2 := [1, 2, 3]
    vecteurB2 := [4, 5, 6]
    paires_vecteurs := [[vecteurA1, vecteurB1], [vecteurA2, vecteurB2]]
    
    produit_scalaire_resultat: ENTIER

    POUR chaque paire DANS paires_vecteurs FAIRE
        // Appel de la procédure qui modifie 'produit_scalaire_resultat'
        dot_product(paire[0], paire[1], produit_scalaire_resultat)

        SI produit_scalaire_resultat = 0 ALORS
            AFFICHER "Les vecteurs", paire[0], " et ", paire[1], " sont orthogonaux."
        SINON
            AFFICHER "Les vecteurs", paire[0], " et ", paire[1], " ne sont pas orthogonaux."
        FIN_SI
    FIN_POUR
FIN_PROGRAMME