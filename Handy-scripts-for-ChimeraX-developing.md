
### Get DiffFit

```python
from chimerax.core import tools
from chimerax.difffit.tool import DiffFitTool
df = tools.get_singleton(session, DiffFitTool, 'DiffFit', create=True)
```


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


### Simulate a volume and zero the densities

```python 
from chimerax.map import Volume
vol = session.models.list(type = Volume)[0]

from chimerax.atomic import Structure
mol = session.models.list(type = Structure)[0]

res = 4.0

from chimerax.map.molmap import molecule_map
mol_vol = molecule_map(session, mol.atoms, res, grid_spacing=vol.data_origin_and_step()[1][0])

from chimerax.difffit.parse_log import zero_cluster_density
work_vol = zero_cluster_density(session, mol_vol, None, vol, 0)

# the second mol
mol = session.models.list(type = Structure)[1]
mol_vol = molecule_map(session, mol.atoms, res, grid_spacing=vol.data_origin_and_step()[1][0])
work_vol2 = zero_cluster_density(session, mol_vol, None, work_vol, 0)
```