**Study Notes**

Please refer to the following repo for more details.

https://github.com/pdaicode/ImageCaptioning/wiki


# Abbreviations
- ppl: proposals

# Notes
The code is closely aligned with [Self-critical Sequence Training for Image Captioning](https://github.com/pdaicode/self-critical.pytorch)

- Base Attention models

https://github.com/jiasenlu/NeuralBabyTalk/blob/4fff4e974781343eeb0ba28e369df893a9cc746f/misc/AttModel.py#L213


- Region feature [[Code]](https://github.com/pdaicode/NeuralBabyTalk/blob/master/misc/model.py#L195)

Paper location Page 5, Section 3.4 (Region feature)

v_i = [v^p_i; v^l_i; v^g_i]

pool_feats = torch.cat((pool_feats, loc_feats, label_feat), 2)

- ./misc/CaptionModel.py
Beam search

- ./misc/rewards.py

- ./misc/model.py

[misc/model.py#L129](https://github.com/pdaicode/NeuralBabyTalk/blob/master/misc/model.py#L129) refers to the sample [1], approximation after Eq(3) [[code]](https://github.com/pdaicode/NeuralBabyTalk/blob/master/misc/model.py#L290)

# Reference
[1] Self-critical Sequence Training for Image Captioning