# markdown

**标题**   ### text
### text
**引用** > text
> hello world
**无序列表**      - text      * text
- nihao
* hello    
**字体**
*斜体*   **加粗**  <u>underline</u>   `行内代码`      :smile:   <mark>hightlight</mark>  :cry:
**事项**   - [ ] text      - [x] text
- [ ] text
- [x] text
**代码块**    ```php
```php
text
```

**数学公式**  首尾是$$
$$$$\frac{\partial f}{\partial x} = 2\sqrt{a}x$$

**行内数学公式** $\theta=x^2$
**角标** 
$H_{2}O$
$E=mc^{2}$
**表格**       |text|:text|text:|

| text1 | :text | text3: |
| ----- | ----- | ------ |
| a     | b     | c      |
| 1     | 2     | 3      |

**脚注**    this is text[^TEST]   部分编辑器不支持
AAAAAAAAA [^TEST]
分割线 ---      ****

---

****

### 行类元素
**链接**    [baidu]删(www.baidu.com)
[baidu](www.baidu.com
请参考[标题1](# markdown)
也可以直接 www.baidu.com
**picture**     ![baidu]删(link)       可相对路径
****
----
# graph TD
**基本语法**
```php
graph TD
A(test) -.-> B[hello]
```
{}      []      ()
-->     -.->       -->|T|     <-->
A --> B # 实线箭头
 B --- C # 实线无箭头
 C -.-> D # 虚线箭头
 D ==> E # 粗线箭头
```php
subgraph 包括
A
B
C
end
```

```mermaid
graph TD
A{helo} --> B(nihao)
B -->|bushi|C[hello world]
subgraph Big
A
B
end
N(START) -.-> A
```
# repository
**emoji**

| code            | emoji |
| --------------- | ----- |
| `:smile:`       | 😄    |
| `:grin:`        | 😁    |
| `:joy:`         | 😂    |
| `:wink:`        | 😉    |
| `:blush:`       | 😊    |
| `:sweat_smile:` | 😅    |
| `:cry:`         | 😢    |
| `:sob:`         | 😭    |
| `:thinking:`    | 🤔    |
| `:confused:`    | 😕    |
