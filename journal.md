# Tp-04 Fusion

3. Je ne pense pas que l'on va avoir de git de fusion 16/12/2026 14:36

4. Car les deux branche sont sur une ligne droite pas de conflit donc git hub applique le fast-forwarding par défaut

6. Deux parents ligne du cat-file :
```
parent 55b58a52820f4885070c460d1566d8bcd187b5e5
parent 48e53d0f87313ca53ca6e17545494c7ab7478823
```

7. Git lg :

```
C:\Users\chabo\Downloads\merge-lab>git lg
*   77f8a38 (HEAD -> main) Merge branch 'feature-b'
|\
| * 48e53d0 (feature-b) Modification dans feature-b
* | 55b58a5 Commit sur un autre fichier
|/
* 66974d9 (feature-a) Question 3 + Reponse
* cc3bac3 Premier commit
```

9. Message d'erreur git:

C:\Users\chabo\Downloads\merge-lab>git merge feature-c
Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.*

```
<<<<<<< HEAD
Ligne 66
=======
Ligne 6
>>>>>>> feature-c
```

git add fichier.txt
git commit -m "Commit merge"

11. Git lg

```
*   af481c3 (HEAD -> main) Commit merge
|\
| * d48627b (feature-c) Modif feature-c
* | 28d239e Modif Main
|/
*   77f8a38 Merge branch 'feature-b'
|\
| * 48e53d0 (feature-b) Modification dans feature-b
* | 55b58a5 Commit sur un autre fichier
|/
* 66974d9 (feature-a) Question 3 + Reponse
* cc3bac3 Premier commit
```

12. Exercice 4 commandes

![alt text](image-1.png)

git rebase réecrit l'historique de commit au dessus d'une nouvelle branche