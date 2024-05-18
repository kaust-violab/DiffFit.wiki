```python
from chimerax.map.volume import volume_list
v = volume_list(session)[0]

from chimerax.map import Volume
session.models.list(type = Volume)

from chimerax.atomic import Structure
session.models.list(type = Structure)

session.tools.list()

session.models.list()

```