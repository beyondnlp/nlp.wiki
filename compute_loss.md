* commpute_loss를 분석하기 위해 코드를 찾아보면 아래의 함수 호출이 메인인 것을 알수 있다.
  * compute_loss : https://github.com/huggingface/transformers/blob/984bc11b0882ff1e5b34ba717ea357e069ceced9/src/transformers/trainer_pt_utils.py#L545
  * https://huggingface.co/transformers/v4.4.2/_modules/transformers/trainer_pt_utils.html
    * LabelSmoother Class
    ```python

    def __call__(self, model_output, labels):
        logits = model_output["logits"] if isinstance(model_output, dict) else model_output[0]
        log_probs = -torch.nn.functional.log_softmax(logits, dim=-1)
        if labels.dim() == log_probs.dim() - 1:
            labels = labels.unsqueeze(-1)

        padding_mask = labels.eq(self.ignore_index)
        # In case the ignore_index is -100, the gather will fail, so we replace labels by 0. The padding_mask
        # will ignore them in any case.
        labels.clamp_min_(0)
        nll_loss = log_probs.gather(dim=-1, index=labels)
        smoothed_loss = log_probs.sum(dim=-1, keepdim=True)

        nll_loss.masked_fill_(padding_mask, 0.0)
        smoothed_loss.masked_fill_(padding_mask, 0.0)

        # Take the mean over the label dimensions, then divide by the number of active elements (i.e. not-padded):
        num_active_elements = padding_mask.numel() - padding_mask.long().sum()
        nll_loss = nll_loss.sum() / num_active_elements
        smoothed_loss = smoothed_loss.sum() / (num_active_elements * log_probs.shape[-1])
        return (1 - self.epsilon) * nll_loss + self.epsilon * smoothed_loss
    ```  

    * 주요 함수
      * [torch.eq()](https://github.com/beyondnlp/nlp/wiki/torch.eq())
        ```python
        >>> torch.eq(torch.tensor([[1, 2], [3, 4]]), torch.tensor([[1, 1], [4, 4]]))
        tensor([[ True, False],
        [False, True]])
        ```
      * [torch.numel()](https://github.com/beyondnlp/nlp/wiki/torch.numel())
        * tensor의 element의 개숫
        ```
        >>> a = torch.randn(1, 2, 3, 4, 5)
        >>> torch.numel(a)
        120
        >>> a = torch.zeros(4,4)
        >>> torch.numel(a)
        16
        ```
      * [torch.gather()](https://github.com/beyondnlp/nlp/wiki/torch.gather())
        ```python
        out[i][j][k] = input[index[i][j][k]][j][k]  # if dim == 0
        out[i][j][k] = input[i][index[i][j][k]][k]  # if dim == 1
        out[i][j][k] = input[i][j][index[i][j][k]]  # if dim == 2        
        ```
      * [torch.clamp()](https://github.com/beyondnlp/nlp/wiki/torch.clamp())
        ```python
        >>> a = torch.randn(4)
        >>> a
        tensor([-1.7120,  0.1734, -0.0478, -0.0922])
        >>> torch.clamp(a, min=-0.5, max=0.5)
        tensor([-0.5000,  0.1734, -0.0478, -0.0922])

        >>> min = torch.linspace(-1, 1, steps=4)
        >>> torch.clamp(a, min=min)
        tensor([-1.0000,  0.1734,  0.3333,  1.0000])
        ```
      * [torch.masked_fill()](https://github.com/beyondnlp/nlp/wiki/torch.masked_fill())
        ```python
        import torch
        import torch.nn.functional as F
        
        sample=torch.FloatTEnsor([[1,2,3], [ 4,5,6]] )
        masked = torch.FloatTensor([[0, 1, 1], [1, 1, 0]] )
        out = sample.masked_fill(mask == 0, 10)
        print(out)
        # tensor([[ 10.000, 2.0000,  3.0000 ],
                  [ 4.0000, 5.0000, 10.0000 ]] )
        
 
        ```