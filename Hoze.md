

import torch
import torch.nn as nn
from torch.nn import functional as F
import urllib.request
# Settings
device = 'cuda' if torch.cuda.is_available() else 'cpu'
block_size = 128
batch_size = 64
n_embd = 192
n_head = 6
n_layer = 4
learning_rate = 3e-4
max_steps = 500
# Download a small training text (Shakespeare)
url = 'https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt'
text = urllib.request.urlopen(url).read().decode('utf-8')
# Turn characters into numbers
chars = sorted(set(text))
vocab_size = len(chars)
stoi = {c: i for i, c in enumerate(chars)}
itos = {i: c for c, i in stoi.items()}
encode = lambda s: [stoi[c] for c in s]
decode = lambda l: ''.join(itos[i] for i in l)
data = torch.tensor(encode(text), dtype=torch.long)
n = int(0.9 * len(data))
train_data, val_data = data[:n], data[n:]
def get_batch(split):
    d = train_data if split == 'train' else val_data
    ix = torch.randint(len(d) - block_size, (batch_size,))
    x = torch.stack([d[i:i+block_size] for i in ix])
    y = torch.stack([d[i+1:i+block_size+1] for i in ix])
    return x.to(device), y.to(device)
# The model: a small transformer
class Block(nn.Module):
    def init(self):
        super().__init__()
        self.ln1 = nn.LayerNorm(n_embd)
        self.attn = nn.MultiheadAttention(n_embd, n_head, batch_first=True)
        self.ln2 = nn.LayerNorm(n_embd)
        self.ff = nn.Sequential(
            nn.Linear(n_embd, 4  n_embd), nn.GELU(), nn.Linear(4  n_embd, n_embd)
        )
    def forward(self, x):
        T = x.size(1)
        mask = torch.triu(torch.ones(T, T, device=x.device), diagonal=1).bool()
        h = self.ln1(x)
        a,  = self.attn(h, h, h, attnmask=mask, need_weights=False)
        x = x + a
        x = x + self.ff(self.ln2(x))
        return x
class TinyGPT(nn.Module):
    def init(self):
        super().__init__()
        self.tok = nn.Embedding(vocab_size, n_embd)
        self.pos = nn.Embedding(block_size, n_embd)
        self.blocks = nn.Sequential(*[Block() for  in range(nlayer)])
        self.ln = nn.LayerNorm(n_embd)
        self.head = nn.Linear(n_embd, vocab_size)
    def forward(self, idx, targets=None):
        B, T = idx.shape
        x = self.tok(idx) + self.pos(torch.arange(T, device=idx.device))
        x = self.blocks(x)
        logits = self.head(self.ln(x))
        loss = None
        if targets is not None:
            loss = F.cross_entropy(logits.view(-1, vocab_size), targets.view(-1))
        return logits, loss
    @torch.no_grad()
    def generate(self, idx, max_new_tokens):
        for  in range(maxnew_tokens):
            logits,  = self(idx[:, -blocksize:])
            probs = F.softmax(logits[:, -1, :], dim=-1)
            nxt = torch.multinomial(probs, 1)
            idx = torch.cat([idx, nxt], dim=1)
        return idx
model = TinyGPT().to(device)
opt = torch.optim.AdamW(model.parameters(), lr=learning_rate)
# Training loop
for step in range(max_steps):
    xb, yb = get_batch('train')
    _, loss = model(xb, yb)
    opt.zero_grad()
    loss.backward()
    opt.step()
    if step % 50 == 0:
        print(f'step {step}: loss {loss.item():.3f}', flush=True)
# Generate some text
start = torch.zeros((1, 1), dtype=torch.long, device=device)
print(decode(model.generate(start, 500)[0].tolist()))
