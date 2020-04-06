<!--
### <Question>
<Answer>
-->

### Examples
* [Spinning Cube](#spinning-cube)

---

### Spinning Cube
`
using UnityEngine;
using UdonSharp;

public class RotatingCubeBehaviour : UdonSharpBehaviour
{
    private void Update()
    {
        transform.Rotate(Vector3.up, 90f * Time.deltaTime);
    }
}
`
