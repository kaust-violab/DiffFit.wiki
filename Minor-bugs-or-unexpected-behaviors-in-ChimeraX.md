1. The `save` command will change the volume's model name but not the molecule's in the Models panel. 
2. ```python
   from chimerax.atomic import Structure
   mol = session.models.list(type = Structure)[0]
   

   mol.atoms.ribbon_coords
   ---------------------------------------------------------------------------
   ValueError                                Traceback (most recent call last)
   Cell In[16], line 1
   ----> 1 mol.atoms.ribbon_coords   
   File ~\AppData\Local\ChimeraX-1.7.1-Dev\bin\Lib\site-packages\chimerax\atomic\molc.py:208, in CFunctions.cvec_property.<locals>.get_prop(self)
       206 shape = ((n,) if vc == 1 or not per_object else (n,vc)) if per_object else (vc.sum(),)
       207 values = empty(shape, value_type)
   --> 208 cget(self._c_pointers, n, pointer(values))
       209 return values if astype is None else astype(values)   
   ValueError: Atom does not hae ribbon coordinate
   ```
   hae -> have

3. https://www.cgl.ucsf.edu/chimerax/docs/devel/modules/atomic/atomic.html
   does nt have -> does not have

