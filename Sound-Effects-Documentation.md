Sound effects are loaded via the CdFile struct:

```
typedef struct {
    s32 loc;        // lba offset, might be a s32
    CdCallbacks cb; // sets g_CdCallback
    s32 size;       // file size
    u8 vabId;       // index for g_VabAddrs, between 0 and 5?
    u8 unkD;        // index for D_800ACD10, between 0 and 6?
    u8 nextCdFileType;
    u8 unkF;
} CdFile;
```

The vabId indicates which VAB to overwrite with the new sound effects. By default the VH and VB files are defined as:

```
CdFile g_LbaStageVh = {0x0000, 19, 0x00000, 3, 3, 0xFF, 14};
CdFile g_LbaStageVb = {0x0000, 17, 0x00000, 3, 3, 0xFF, 0};
```

So they use vabId 3. The locations and sizes get overwritten when loading:

```
        if (g_LoadFile == CdFile_StageSfx) {
            g_LbaStageVh.loc = g_StagesLba[g_LoadOvlIdx].vhOff;
            g_LbaStageVh.size = g_StagesLba[g_LoadOvlIdx].vhLen;
            g_LbaStageVb.size = g_StagesLba[g_LoadOvlIdx].vbLen;
        }
```

And the vabId to load into gets set later:

```
        g_VabId = cdFile->vabId;
```

Which gets used later to load the VH and VB into vabId 3.

```
        res = SsVabOpenHeadSticky(g_Cd.addr, g_VabId, g_VabAddrs[g_VabId]);
...
    D_80137FA8 = SsVabTransBodyPartly(g_Cd.overlayCopySrc, len, g_VabId);
```

This means that every sound effect with vabId 3 refers to different sounds depending on the stage overlay that is loaded. For example:

```
        {
            "id": 265,
            "id_hex": "109",
            "ram_addr": "800BFC93",
            "vabid": 3,
            "prog": 2,
            "note": 65,
            "volume": 120,
            "unk4": 0,
            "tone": 0,
            "unk6": 50
        },
```

See `assets/dra/sfx.json`