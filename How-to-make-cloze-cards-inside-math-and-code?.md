Logseq's Cloze Syntax and Cloze Org Blocks are great for making normal cloze cards. But using those syntax to make cards inside latex math and code is messy. 
In those cases we can use the replacecloze property.

# (a) replacecloze Property
The replacecloze property takes a sequence of strings and regex as input and converts the matching values in the block to clozes.
Although, the sequence needs not to be wrapped by quotes (`"`), it is however recommended to do so as logseq will recognize it as a page otherwise.

**Example 1**
```md
replacecloze:: " '\sqrt{ a^{2}+b^{2} }' "
The Pythagorean theorem is
$$c=\sqrt{ a^{2}+b^{2} }$$
```
<p align="center">
      <img alt="ReplaceClozeTut1.gif" width="640px" src="https://user-images.githubusercontent.com/49021233/145706370-46c4ee29-c0bd-42cd-a51b-3fcbc8fe4f8e.gif" />
</p>

**Example 2**
```md
replacecloze:: " 'a^{2}+b^{2}', /(c\^2|c )/gi "
The Pythagorean theorem is
$$c =\sqrt{ a^{2}+b^{2} }$$
$$c^2= a^{2}+b^{2}$$
```
<p align="center">
      <img alt="ReplaceClozeTut2.gif" width="640px" src="https://user-images.githubusercontent.com/49021233/145706374-42d48070-c7f3-4163-b39c-0f41b116e784.gif" />
</p>