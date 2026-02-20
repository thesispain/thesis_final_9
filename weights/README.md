# Weight Naming Convention

All weights saved with `strict=True` compatibility guaranteed.

## Folder Structure

```
weights/
├── phase2_ssl/
│   ├── ssl_bert.pth          # BERT encoder after SSL pretraining
│   └── ssl_bimamba.pth       # BiMamba encoder after SSL pretraining
├── phase3_teachers/
│   ├── teacher_bert.pth      # BERT classifier (SSL → fine-tuned)
│   ├── teacher_bimamba.pth   # BiMamba classifier (SSL → fine-tuned)
│   └── teacher_unimamba.pth  # UniMamba classifier (trained from scratch)
├── phase4_kd/
│   └── student_kd.pth        # UniMamba student distilled from BiMamba teacher
└── phase5_ted/
    └── student_ted.pth       # Student with blockwise exit heads (8/16/32)
```

## Rules
- Every `load_state_dict` uses `strict=True`
- Architecture is defined ONCE in the notebook, never redefined
- Each weight file is saved immediately after training completes
- Git commit after each phase
