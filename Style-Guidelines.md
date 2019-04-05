## Style guidelines
### Généralités
- Nous suivons les mêmes conventions qu'IntelliJ IDEA utilise par défaut.
- Pour s'assurer du bon format du code, on peut donc cliquer sur `Code -> Reformat code` dans cet IDE.
- Indentation : 4 espaces.
- Toujours englober les conditions et boucles avec des accolades, même s'il n'y a qu'une instruction.
- Toujours spécifier `@Override` sur les méthodes que l'on surcharge.
- Lombok :
    - Ne pas utiliser `@Data`, cela génère `EqualsAndHashCode` et `ToString` sur tous les champs, ce qui peut occasionner des exécutions cycliques quand on a des relations bidirectionnelles entre les classes.
    - Toujours utiliser `@EqualsAndHashCode` et `@ToString` en précisant les champs avec l'attribut `of=...`.

### Exemple
L'exemple suivant illustre la forme que doit prendre tout fichier dans le projet.

```java
/*
 * Filename: Example.java
 * Creation date: 24.03.2019
 */

package ch.heigvd.pro.SiTR;

import java.util.LinkedList;

/**
 * Description of the class
 * @author Timon, Pumba
 */
@Getter
@ToString(of = {"field", "ll"})
public class Example extends Other {
    // Description of the field (if necessary)
    @Setter private int field;

    // Description of the field (if necessary)
    @NonNull private LinkedList<Ex> ll;

    /**
     * Description of the method
     * @param obj Description of the parameter
     * @param three Description of the parameter
     * @return description of the return value
     */
    @Override
    public double method(Ex obj, int three) {
        if (obj != null) {
            return obj.getNum / three;
        }
        else {
            return 0.0;
        }
    }
}
```
