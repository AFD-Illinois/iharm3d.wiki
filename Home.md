Welcome to the iharm3d wiki!

output format (3.5/6)

```
/header/cour     float
       /fel0     float
       /gam      float
       /gam_e    float
       /gam_p    float
       /tf       float
       /tptemax  float
       /tptemin  float

/header/gridfile        string
       /metric          string
       /reconstruction  string
       /version         string
       /prim_names      string[NVARS]

/header/n1      int
       /n2      int
       /n3      int
       /n_prim  int
       /n_prims_passive  int
       /has_electrons    int

/header/geom/dx1      float
            /dx2      float
            /dx3      float
            /startx1  float
            /startx2  float
            /startx3  float
            /n_dim    int

# if /header/metric == "mks", then 
/header/geom/mks/Reh
                /Rin
                /Rout
                /a
                /hslope

# if /header/metric == "mmks", then
/header/geom/mmks/Reh
                 /Rin
                 /Rout
                 /a
                 /hslope
                 /mks_smooth
                 /poly_alpha
                 /poly_xt

/dt                 float               
/dump_cadence       float
/full_dump_cadence  float
/t                  float 

/is_full_dump  int
/n_dump        int
/n_step        int

/jcon      float[N1][N2][N3][4]
/prims     float[N1][N2][N3][NVARS]

# nothing beyond this point is guaranteed
/fail    int[N1][N2][N3]
/divB    float[N1][N2][N3]   
/gamma   float[N1][N2][N3]

/extras ...

```