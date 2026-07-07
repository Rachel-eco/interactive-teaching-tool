# Knowledge Verification Protocol

This document defines the step-by-step process for verifying that the scientific/mathematical knowledge encoded in a teaching tool is correct and properly sourced.

## Verification Levels

Every knowledge claim in the tool receives one of these verification levels:

| Level | Label | Meaning | Display in tool |
|-------|-------|---------|-----------------|
| 1 | **Confirmed** | Verified against 2+ authoritative sources that agree | No special marking (default) |
| 2 | **Approximate** | Verified as an approximation; exact treatment exists but is too complex for this tool | Yellow note: "Simplified model — see References for exact treatment" |
| 3 | **Pedagogical simplification** | Deliberately simplified for teaching purposes (e.g., ignoring second-order effects) | Orange note: "Pedagogical simplification: [what was simplified and why]" |
| 4 | **Unverified** | Could not find authoritative confirmation | Red warning: "This model has not been independently verified. See References." |

## Source Hierarchy

When sources conflict, use this priority order:

1. **User-cited textbook** — If the teacher specified a textbook, it is the ground truth for this tool
2. **Peer-reviewed paper** — Published in a recognized journal
3. **National standards body** — e.g., NIST, IUPAC, IAU
4. **Authoritative textbook** — Widely-adopted textbook in the field (e.g., Griffiths for E&M, Lehninger for biochemistry)
5. **University course material** — .edu domains, OpenCourseWare
6. **Educational platform** — Khan Academy, OpenStax, PhET
7. **Wikipedia** — Acceptable for non-controversial facts, but always cross-check

## Source Record Format

For each verified claim, create a record like this:

```json
{
  "claim": "Logistic growth follows dN/dt = rN(1 - N/K)",
  "verification_level": 1,
  "sources": [
    {
      "title": "Essentials of Ecology",
      "authors": "Townsend, Begon, Harper",
      "edition": "3rd",
      "page": "156",
      "year": 2008,
      "type": "textbook",
      "url": ""
    },
    {
      "title": "Logistic Population Growth Model",
      "authors": "Khan Academy",
      "type": "educational-platform",
      "url": "https://www.khanacademy.org/science/ap-biology/ecology-ap/population-ecology-ap/a/logistic-population-growth"
    }
  ],
  "notes": ""
}
```

For a pedagogical simplification:

```json
{
  "claim": "Projectile motion neglects air resistance",
  "verification_level": 3,
  "sources": [
    {
      "title": "University Physics",
      "authors": "Young, Freedman",
      "edition": "15th",
      "page": "82",
      "year": 2019,
      "type": "textbook",
      "url": ""
    }
  ],
  "notes": "Air resistance (quadratic drag) is neglected to focus on the parabolic trajectory. The full treatment with drag is in Chapter 5 of the same textbook."
}
```

## Verification Checklist

Before encoding any claim into the tool's JavaScript:

- [ ] Can I state the claim precisely? (Not vague intuition — a specific equation, relationship, or fact.)
- [ ] Have I found at least one authoritative source that states this claim?
- [ ] If the claim is an approximation, do I know what the exact version is and why I'm simplifying?
- [ ] If sources disagree, have I resolved the conflict using the hierarchy above?
- [ ] Have I recorded the source with enough detail that a student could look it up?

## Searching for Sources

When verifying a claim, use these search strategies:

1. **Start specific**: Search for the exact equation or term + "textbook" or "derivation"
2. **Check OpenStax**: Free, peer-reviewed textbooks at openstax.org — excellent for physics, math, biology, chemistry
3. **Check university pages**: Search `[topic] site:.edu` for lecture notes
4. **Check scholarly articles**: For cutting-edge topics, search Google Scholar or arXiv
5. **Cross-reference**: Find the same claim in at least 2 independent sources

## Example: Verifying a Population Dynamics Tool

**Claim 1**: "Exponential growth: N(t) = N0 * e^(rt)"
- Found in: Townsend et al. "Essentials of Ecology" p.154; Khan Academy "Exponential growth"
- Level: 1 (Confirmed)

**Claim 2**: "Logistic growth: dN/dt = rN(1 - N/K)"
- Found in: Townsend et al. p.156; OpenStax Biology 2e p.1144
- Level: 1 (Confirmed)

**Claim 3**: "At N = K, growth rate is zero"
- This is a direct consequence of Claim 2 (substitute N=K)
- Level: 1 (Confirmed, derived from Claim 2)

**Claim 4**: "The simulation uses Euler's method with dt = 0.1"
- Euler's method is a first-order approximation; RK4 would be more accurate
- Level: 3 (Pedagogical simplification — Euler is simpler for students to understand)
- Note: "Uses Euler's method for numerical integration. More accurate methods (RK4) exist but add complexity."

## Chinese Textbook Sources

For tools used in Chinese higher education, the following authoritative Chinese textbooks should be used as primary sources when available. These are widely adopted in Chinese universities and are considered equivalent to Level 4 (Authoritative textbook) in the Source Hierarchy.

### Ecology & Environmental Science

| Subject | Textbook | Author(s) | Publisher | Notes |
|---------|----------|-----------|-----------|-------|
| 生态学基础 | 《生态学》 | 孙儒泳 等 | 高等教育出版社 | 面向21世纪课程教材，含种群动力学、群落生态 |
| 普通生态学 | 《普通生态学》 | 尚玉昌 | 北京大学出版社 | 含Lotka-Volterra模型推导 |
| 植物生态学 | 《植物生态学》 | 姜汉侨 等 | 高等教育出版社 | 含植被调查方法、群落分类 |
| 环境生态学 | 《环境生态学》 | 盛连喜 等 | 高等教育出版社 | 含污染生态、恢复生态 |

### Chemistry

| Subject | Textbook | Author(s) | Publisher | Notes |
|---------|----------|-----------|-----------|-------|
| 物理化学 | 《物理化学》（上/下） | 傅献彩 等 | 高等教育出版社 | 第5版，含化学动力学、热力学 |
| 无机化学 | 《无机化学》 | 武汉大学/吉林大学 | 高等教育出版社 | 含化学平衡常数推导 |
| 分析化学 | 《分析化学》 | 武汉大学 | 高等教育出版社 | 含酸碱滴定、配位滴定 |

### Physics

| Subject | Textbook | Author(s) | Publisher | Notes |
|---------|----------|-----------|-----------|-------|
| 普通物理学 | 《普通物理学》 | 程守洙、江之永 | 高等教育出版社 | 含力学、波动、电磁学 |
| 力学基础 | 《力学》 | 舒幼生 | 北京大学出版社 | 含牛顿力学、振动与波 |
| 电磁学 | 《电磁学》 | 赵凯华、陈熙谋 | 高等教育出版社 | 含麦克斯韦方程 |

### Mathematics

| Subject | Textbook | Author(s) | Publisher | Notes |
|---------|----------|-----------|-----------|-------|
| 高等数学 | 《高等数学》（上/下） | 同济大学数学系 | 高等教育出版社 | 含微积分、常微分方程 |
| 线性代数 | 《线性代数》 | 同济大学数学系 | 高等教育出版社 | 含矩阵、特征值 |
| 概率统计 | 《概率论与数理统计》 | 浙江大学 | 高等教育出版社 | 含CLT、假设检验 |

### Verifying Chinese Sources

When a teacher cites a Chinese textbook:

1. **Confirm edition**: Chinese textbooks are frequently revised (e.g., 傅献彩《物理化学》从第1版到第5版). Always verify which edition is being used, as page numbers and even equations may differ between editions.
2. **Cross-reference with international sources**: When possible, verify the same claim in both the Chinese textbook and an international source (e.g., 傅献彩 for chemical kinetics + Atkins' Physical Chemistry).
3. **Handle translation differences**: Some Chinese textbooks translate terms differently (e.g., "逻辑斯蒂增长" vs "Logistic growth"). Record both the Chinese and English terms in the source record.
4. **Search strategies for Chinese sources**:
   - Search `[方程/术语] + 教材` or `[方程/术语] + 推导`
   - Check CNKI (中国知网) for peer-reviewed Chinese articles
   - Check Baidu Scholar for Chinese textbook excerpts
   - Many Chinese textbooks have companion websites with errata

### Example Source Record (Chinese Textbook)

```json
{
  "claim": "可逆反应 A⇌B 的平衡常数 K = kf/kr",
  "verification_level": 1,
  "sources": [
    {
      "title": "物理化学（下册）",
      "authors": "傅献彩, 侯文华",
      "edition": "第5版",
      "page": "218",
      "year": 2005,
      "type": "textbook",
      "publisher": "高等教育出版社",
      "url": ""
    },
    {
      "title": "Atkins' Physical Chemistry",
      "authors": "Atkins, de Paula",
      "edition": "11th",
      "page": "215",
      "year": 2018,
      "type": "textbook",
      "url": ""
    }
  ],
  "notes": "中文术语：平衡常数(equilibrium constant)；正向速率常数 kf，逆向速率常数 kr"
}
```
