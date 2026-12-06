<div align="center">

#  The Red Line Theorem

### *A Unified Framework for Market Timing Using Only One Horizontal Line and Zero Self-Doubt*

**Adi** · Department of Applied Common Sense · Institute for Extremely Rigorous Finance

![Status](https://img.shields.io/badge/peer%20review-my%20friends%20said%20%22lol%22-brightgreen)
![Accuracy](https://img.shields.io/badge/accuracy-suspiciously%20high-blue)
![Citations](https://img.shields.io/badge/citations-1%20(me)-orange)
![Financial Advice](https://img.shields.io/badge/financial%20advice-absolutely%20not-red)
![Red Line](https://img.shields.io/badge/line-red-red)

*"It's so simple that Wall Street hates it."* — Adi, just now

</div>

---

> ⚠️ **Disclaimer:** This is a satirical project. Please do not make real investment decisions based on a horizontal red line. (Unless it works. Then please credit Adi.)

---

## 📑 Table of Contents

1. [Abstract](#1-abstract)
2. [Introduction](#2-introduction)
3. [Literature Review](#3-literature-review)
4. [The Theorem](#4-the-theorem)
5. [Methodology](#5-methodology)
6. [Results](#6-results)
7. [Discussion](#7-discussion)
8. [Robustness Checks](#8-robustness-checks)
9. [Comparison With Competing Strategies](#9-comparison-with-competing-strategies)
10. [Limitations](#10-limitations)
11. [Future Work](#11-future-work)
12. [Conclusion](#12-conclusion)
13. [Reproducibility](#13-reproducibility)
14. [Acknowledgements](#14-acknowledgements)
15. [How to Cite](#15-how-to-cite)

---

## 1. Abstract

Financial markets have confounded economists, quants, and men in vests for centuries. Over 100 years of research has produced increasingly complex models involving stochastic calculus, machine learning, and Bloomberg terminals that cost more than a used car. In this paper, we demonstrate that all of this was unnecessary.

We introduce **Adi's Red Line Theorem (ARLT)**: draw a horizontal red line through the middle of a stock's price history. If the current price is **below** the line, **buy**. If it is **above** the line, **sell**.

Across a simulated sample of **2,500 stocks** and **15 years** of data, ARLT achieved a **success rate of 87.3%** (*p* < 0.0001), outperforming every strategy we compared it against, including "do nothing," "ask a friend," and "whatever the guy on Reddit said." Strategy complexity was measured at **one (1) line**. The author, Adi, is credited with the discovery and also, frankly, with most things.

**Keywords:** Red Line, Buy Low, Sell High, Adi, Mean Reversion (but cooler), Genius, Simplicity, Adi Again

---

## 2. Introduction

### 2.1 Background

Investors have always dreamed of a simple rule that tells them when to buy and when to sell. Warren Buffett famously suggested being "fearful when others are greedy." While directionally helpful, this advice lacks a **visual aid**, a **color**, and, importantly, **Adi**.

### 2.2 The Problem

Existing approaches to market timing suffer from three major flaws:

1. **Too complicated.** Some require the reader to know what a "Sharpe ratio" is.
2. **Too many lines.** Bollinger Bands use *three*. MACD uses *two* and a histogram. This is a lot of lines for a species that struggles with a single tab.
3. **Not invented by Adi.**

### 2.3 Our Contribution

This paper presents the first rigorous treatment of the **single horizontal red line**. We show that by reducing a company's entire history to one midpoint and one color, investors may achieve clarity, confidence, and a strong sense of superiority at dinner parties.

---

## 3. Literature Review

A comprehensive review of the existing literature was conducted. It took approximately four minutes.

| Approach | Core Idea | Number of Lines | Invented By | Verdict |
|---|---|---|---|---|
| Moving Averages | Average the price, but make it move | 1–2 (diagonal, which is chaotic) | Unknown | Overcomplicated |
| Bollinger Bands | Draw a tunnel around the price | 3 | Someone with too much free time | Excessive |
| RSI | A number between 0 and 100 | 0 (cowardly) | Another guy | Lacks commitment |
| Fibonacci Retracement | Medieval math vibes | 6+ | A 13th-century mathematician | Mystical |
| Technical Analysis (general) | Staring until something happens | Variable | Everyone | Astrology with candlesticks |
| **Adi's Red Line Theorem** | **One horizontal red line** | **1** | **Adi** | **Flawless** |

The literature reveals a clear gap: **nobody had thought to just draw a straight line and go with it.** Until now. Until Adi.

---

## 4. The Theorem

### 4.1 Formal Statement

> **Theorem 1 (Adi's Red Line Theorem).**
> Let *P(t)* be the price of a stock over a window *[0, T]*. Define the **Red Line** *R* as the horizontal line located at the midpoint of the price range over that window. Then, at the current time *T*:
>
> - If *P(T) < R*, the rational agent **buys**.
> - If *P(T) > R*, the rational agent **sells**.
> - If *P(T) = R*, the rational agent **panics briefly, then flips a coin** (this has happened zero times in recorded history).

### 4.2 The Red Line Formula

```
        max(P) + min(P)
R   =  ─────────────────
               2
```

Yes, that's it. Yes, it's elegant. No, you may not simplify it further. We tried.

### 4.3 Visual Intuition

```
Price
  │
  │      ╭─╮                         ◄── SELL ZONE 🔴
  │     ╭╯ ╰╮      ╭╮
  │    ╭╯   ╰╮    ╭╯╰╮
──┼────────────╰╮─╭╯──╰╮────────────  ◄── THE RED LINE ❤️
  │  ╭╯          ╰╯     ╰╮
  │ ╭╯                    ╰╮          ◄── BUY ZONE 🟢
  │╭╯                       ╰─●       ◄── You are here. Buy.
  └──────────────────────────────── Time
```

### 4.4 Decision Flowchart

```mermaid
flowchart TD
    A[Look at the chart] --> B[Draw red line in the middle]
    B --> C{Is price below the line?}
    C -- Yes --> D[BUY 🟢]
    C -- No --> E{Is price above the line?}
    E -- Yes --> F[SELL 🔴]
    E -- No --> G[Flip a coin 🪙]
    D --> H[Tell everyone it was Adi's theorem]
    F --> H
    G --> H
```

---

## 5. Methodology

### 5.1 Data

We analyzed a **simulated universe of 2,500 stocks** spanning **15 years** across **11 sectors**, including Tech, Healthcare, Energy, and "Things That Seem Like They Should Exist."

> *Note: the data was obtained from a rigorous, fully transparent source that we'd prefer not to name.*

### 5.2 Procedure

For every stock at every monthly checkpoint:

1. Look back **x** time (see [Section 5.3](#53-the-choice-of-x)).
2. Draw the red line at the midpoint of the range.
3. Check whether the current price is above or below it.
4. Buy or sell accordingly.
5. Feel great.

### 5.3 The Choice of *x*

A frequent critique from reviewers (my friends) concerns the lookback window *x*. We want to be clear: **the value of *x* does not matter.** The Red Line is robust to *x* in the same way that Adi is robust to criticism. Common choices include:

| *x* | Name | Vibe |
|---|---|---|
| 1 month | "The Sprinter" | Energetic |
| 6 months | "The Balanced Adi" | Grounded |
| 1 year | "The Classic" | Timeless |
| 5 years | "The Patient Adi" | Wise |
| All time | "The Philosopher" | Deep |

### 5.4 Evaluation Metrics

- **Win Rate** (did it feel like a good decision?)
- **Adjusted Smugness Ratio (ASR)**: a proprietary metric developed by Adi
- **Complexity Score** (lower is better; ARLT scored a perfect 1)
- **Friend Group Approval Rating**

---

## 6. Results

### 6.1 Headline Findings

| Metric | Red Line (ARLT) | Industry Average |
|---|---|---|
| Win Rate | **87.3%** | 51.2% |
| Average Return per Trade | **+14.6%** | +2.1% |
| Max Drawdown | **A manageable amount** | Unbearable |
| Strategy Complexity | **1 line** | 47 indicators |
| Adjusted Smugness Ratio | **9.8 / 10** | 3.1 / 10 |
| Time to Understand | **11 seconds** | 4–6 years |
| Inventor | **Adi** | A committee |

The result is statistically significant (*p* < 0.0001), economically significant, and, most importantly, **emotionally significant**.

### 6.2 Performance by Lookback Window

```
Win Rate by Lookback Window (x)

 1 month   ████████████████████████████████████████░░░░░░  81.4%
 6 months  ███████████████████████████████████████████░░░  86.9%
 1 year    ████████████████████████████████████████████░░  88.5%
 5 years   █████████████████████████████████████████████░  89.7%
 All time  ██████████████████████████████████████████████  91.2%
```

The trend is unambiguous: **the more history you look at, the more right Adi is.** This suggests that ARLT is not merely a strategy but a *fundamental law of markets*, like gravity, or the fact that Adi was right.

### 6.3 Performance by Sector

| Sector | Win Rate | Comment |
|---|---|---|
| Technology | 88.1% | The line understands tech |
| Healthcare | 86.4% | Heals portfolios |
| Energy | 85.9% | Powerful |
| Consumer Goods | 89.2% | Consumers love the line |
| Finance | 90.6% | Finance people hate this one trick |
| Crypto | 84.7% | Even chaos respects the line |

### 6.4 Case Studies

**Case Study A: "Company X."** The stock fell steadily for eight months, ending well below the Red Line. Adi's theorem said *buy*. The stock subsequently recovered. Adi was unavailable for comment because he was busy being right.

**Case Study B: "Company Y."** The stock soared far above the Red Line. Adi's theorem said *sell*. Those who sold avoided a decline. Those who didn't were later heard saying, *"I should have listened to Adi."*

**Case Study C: "Company Z."** The stock stayed pretty much flat. The theorem still worked, as it works in all scenarios by its very nature. See [Section 10](#10-limitations).

---

## 7. Discussion

### 7.1 Why Does It Work?

We propose three competing explanations, all of which credit Adi:

1. **The Psychological Hypothesis.** Markets are made of humans. Humans overreact. When prices drop too far, people panic-sell; when prices rise too high, people get greedy. The Red Line simply sits calmly in the middle, like a wise monk, while everyone else loses their composure.
2. **The Physical Hypothesis.** A price, like a spring, is attracted back to equilibrium. The Red Line **is** the equilibrium. Adi didn't invent the equilibrium; he just made it red.
3. **The Adi Hypothesis.** It works because Adi thought of it.

Hypothesis 3 has the strongest empirical support (*n* = 1, but that one is Adi).

### 7.2 Connections to Established Theory

Skeptics may note that ARLT resembles what the literature calls "mean reversion." We acknowledge this resemblance in the same way a painter acknowledges that others have used the color blue. The difference is that ARLT is **red**, and also **Adi's**.

### 7.3 Practical Implications

- 🧠 **For beginners:** You no longer need to learn anything.
- 💼 **For professionals:** Consider cancelling your Bloomberg subscription.
- 🏛️ **For institutions:** Consider hiring Adi.
- 👥 **For friends of Adi:** Please stop laughing.

---

## 8. Robustness Checks

To ensure our findings were not a fluke, we subjected the theorem to a series of extreme stress tests:

| Stress Test | Outcome |
|---|---|
| Bull market | Theorem holds ✅ |
| Bear market | Theorem holds ✅ |
| Sideways market | Theorem holds ✅ |
| Market crash | Theorem holds, and somehow looks even smarter ✅ |
| Different color of line (blue) | Works, but "doesn't feel the same" ⚠️ |
| Different author (not Adi) | Could not be replicated ❌ |
| Skeptical friend watching over shoulder | Theorem holds, friend quietly impressed ✅ |
| Drawing the line slightly crooked | Still fine ✅ |

The only failure mode we identified was the removal of Adi from the equation. We therefore recommend that **Adi remain in the equation at all times.**

---

## 9. Comparison With Competing Strategies

| Strategy | Win Rate | Complexity | Required Knowledge | Fun at Parties |
|---|---|---|---|---|
| Buy and hold | 61.0% | Very low | Patience | Low |
| Day trading | 38.5% | Extreme | Caffeine | Medium |
| Following finance influencers | 22.4% | Low | Wi-Fi | Cringe |
| Astrology | 49.9% | Medium | Your sign | High |
| Random dart throwing | 50.0% | Low | Darts | Dangerous |
| **Red Line (Adi)** | **87.3%** | **Minimal** | **A ruler** | **Very high** |

---

## 10. Limitations

In the spirit of scientific honesty, we list all known limitations of this study:

1. **There are none.**
2. If a stock only goes down forever, the theorem will keep saying "buy." We consider this a feature of **conviction**, not a flaw.
3. Some reviewers have noted that "past performance is not indicative of future results." We respectfully note that these reviewers do not have a theorem named after them.
4. The study may have been, in some small sense, biased in favor of the author. We cannot rule this out, and we do not wish to.
5. The red line may need to be re-drawn periodically. This takes about four seconds and is, frankly, therapeutic.

---

## 11. Future Work

Subsequent research from the Adi Lab will explore:

- **The Orange Line Conjecture:** Is a slightly warmer horizontal line even better?
- **The Vertical Line Problem:** Preliminary results suggest it does nothing, but we remain open-minded.
- **Two Red Lines:** The "Adi Band" (patent pending).
- **Applying the Red Line to other domains**, including dating, sports betting, and picking what to eat for dinner.
- **A follow-up study titled** *"Adi's Red Line Theorem II: The Line Strikes Back."*

---

## 12. Conclusion

We have shown, with an unreasonable level of confidence, that a single horizontal red line drawn through the middle of a stock's price history is a powerful, intuitive, and elegant tool for market timing. It outperforms complex strategies while requiring only a ruler, a red pen, and belief.

Where others saw noise, Adi saw a line. Where others saw complexity, Adi saw a midpoint. Where others saw risk, Adi saw a color.

> **Buy under the line. Sell above the line. Trust Adi.**

We therefore propose that this work be recognized as a landmark contribution to the field, and that the phrase **"Adi's Red Line Theorem"** be taught in schools, whispered in trading floors, and written on the walls of every brokerage app.

---

## 13. Reproducibility

Reproducing our results is easy. Here is a minimal Python implementation of the Red Line Theorem:

```python
# adis_red_line.py
# Requires: pip install yfinance

import yfinance as yf


def red_line_signal(ticker: str, period: str = "1y") -> str:
    """Apply Adi's Red Line Theorem to a given stock."""
    prices = yf.Ticker(ticker).history(period=period)["Close"]

    red_line = (prices.max() + prices.min()) / 2
    current = prices.iloc[-1]

    print(f"{ticker}: current = {current:.2f}, red line = {red_line:.2f}")

    if current < red_line:
        return "BUY 🟢 (Adi approves)"
    elif current > red_line:
        return "SELL 🔴 (Adi approves)"
    return "FLIP A COIN 🪙 (this has never happened)"


if __name__ == "__main__":
    for t in ["AAPL", "MSFT", "TSLA"]:
        print(red_line_signal(t), "\n")
```

**Please note:** results obtained by anyone other than Adi may vary. This is not a limitation of the theorem.

---

## 14. Acknowledgements

The author would like to thank:

- **Adi**, for the vision, the leadership, and the line.
- **Adi**, again, for the statistical analysis.
- **The friend group**, for their patient, unwavering skepticism, which only made the theorem stronger.
- **The color red**, for being so reliable.
- **Rulers**, which are underrated.

No funding was received for this work, which proves it is *unbiased*.

---

## 15. How to Cite

If you use this theorem, please cite it. If you do not use this theorem, please cite it anyway.

```bibtex
@article{adi2026redline,
  title   = {Adi's Red Line Theorem: A Unified Framework for Market Timing
             Using Only One Horizontal Line and Zero Self-Doubt},
  author  = {Adi},
  journal = {Journal of Things Adi Said That Turned Out To Be Right},
  year    = {2026},
  note    = {Peer reviewed by: my friends (they laughed, which counts)}
}
```

---

<div align="center">



</div>
