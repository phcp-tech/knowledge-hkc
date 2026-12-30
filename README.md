English | [简体中文](./README-zh.md)

# HKC: Human Knowledge Classification


HKC is a human-centered knowledge classification method defined by identifying the relationship between Human and the Self(Philosophy), Human and the Divine(Religion), Human and Human(Society/Culture/Art), Human and Nature(Science/Technology).


## 1 Definition of knowledge

**Data**: Unprocessed information

**Information**: Derived by associating facts with a given context

**Knowledge**: Associating the information in a certain context with information obtained from different contexts

**Wisdom**: General principles derived from completely different knowledge.


## 2 Definition of HKC

Currently, different countries in the world use different book classification methods to classify books, such as the Dewey Decimal Classification DDC<sup>[1]</sup>, Universal Decimal Classification UDC<sup>[2]</sup> derived from DDC, the Library of Congress Classification LCC<sup>[3]</sup>, the Chinese Library Classification CLC<sup>[4]</sup>, etc. These methods have their own pros and cons. For example, the Dewey classification method has a long history, but it does not support the classification of emerging sciences and technologies enough. For example: computer science, such an important area but is only placed in the general category; The Library of Congress classification method assigns a large amount of numbering to books from Europe and America, reflecting the strong position of American culture in world culture but not paying enough attention to the culture of other regions; The Chinese library classification method appears to be quite ideological, etc. All of these have failed to meet the classification needs of books in the modern information society, which is not beneficial to roll them out. Therefore it is imperative to create a new classification method.

Based on UDC, we have created a new classification method, referred to as **HKC (Human Knowledge Classification)**, which is not only suitable for book classification, but also to meet the requirements of current information development, preparing for the future dissemination of human civilization.

The classification principle of HKC is human-centered, distinguishing the relationship between human and external objects, and classifying according to the relationship between Human and the Self, Human and the Divine, Human and Human, and Human and Nature:

**Relationship between Human and the Self**: one is the only person who is respected from heaven to earth. If one loses themself, the world will not exist and there will be no meaning for it. This category covers philosophy, epistemology, psychology, self-achievement, etc., which are purely individual experiences and feelings;

**Relationship between Human and the Divine**: Considering the huge impact of religions on human society, and to not make too much changes to the original UDC classification method, a separate relationship was established, that is, the relationship between human and the Divine. A separate category was reserved for religion;

**Relationship between Human and Human**: growth up, one first comes into contact with parents and family, then schools, society, and nation. All these are intertwined with relationships between people. In fact, it is sociology;

**Relationship between Human and Nature**: This part of the content can be classified as natural science and technology.


## 3 HKC Classification

The specifics of the HKC classification method is as follows, generally following the UDC classification method, and some classifications have been adjusted. The latest and more detailed content will be promptly published on the HKC website, please see: https://hkc.wiki

HKC uses the following principles for sorting classifications: chronological order, causal relationship, level of importance.

### 3.1 H0: The relationship between Human and the Self

Sorted causally.

0: Philosophy

01: Metaphysics

02: Epistemology

03: Logic

04: Aesthetics

05: Ethics

06: Psychology

07: Consciousness Studies: This is a new classification added to the philosophy category. It contains Vijnanavada (071). Buddhist Vijnanavada has a huge and irreplaceable role in understanding the world and knowing oneself.

### 3.2 H1：The relationship between Human and the Divine

Sorted chronologically in the order of religions' emergences.

11: Hinduism

12: Judaism

13: Buddhism

14: Christianity

15: Taoism

16: Islam

17: Bahá'í Faith

18: Ethnic Religion

[Note] According to HKC's definition of religion, the problem raised by Matteo Ricci, an Italian Catholic missionary who came to China in the 17th century, can be solved. That is, "Is Confucianism a religion?"<sup>[5]</sup>, which has caused many debates in the academic world. In fact, the answer is very direct and simple: Confucianism is not a religion since it focuses not on the relationship between human and the Divine, but on the relationship between human and human.


### 3.3 H2：The relationship between Human and Human

Sorted causally. This category occupies 3 major categories numbered 3/4/5, which are society/culture/art. The UDC cultural and artistic classification numbering are 8 and 7, which have been adjusted here.

**2: Society** 

Sorted in chronological order of contact between people.

21: Family

22: Sociology

23: Economics

24: Politics

25: Law

26: State

27: Globalization

28: Management


**3: Culture**

The UDC stipulates that this category is defined by each library themselves.

31: Education

32: Linguistics

33: History

34: Geography

35: Anthropology

36: National Culture

**4: Art**

Sorted in chronological order of emergence.

41: Music

42: Painting

43: Literature

44: Dance and Theater

45: Sculpture

46: Photography and Film

47: Games and Sports

48: National Art


### 3.4 H3: The relationship between Human and Nature

This category is divided into science and technology, and reserving a major category for future technologies.

**5: Science**

Sorted in both chronological order of emergence and causality.

51: Math

52: Biology

53: Physics

54: Chemistry

55: Geoscience

56: Astronomy

57: Medicine

**6: Technology**

Sorted in chronological order of emergence.

61: Agriculture

62: Industry

63: Materials

64: Architecture

65: Transportation

66: Energy

67: Communication

68: Information

69: Aeronautics

6A: Astronautics


### 3.5 H4: The relationship between Human and New Civilization

With the development of human technology, artificially created life forms and artificial intelligence life forms will appear. The civilizations developed by these two life forms will inevitably develop relations with humans. These two relationships cannot be included in any of the above relationships.

In addition, there is a kind of relationship-corresponding object in nature that is currently unknown to humans and it is uncertain whether it exists or not, that is, extraterrestrial life. This kind of relationship cannot be classified into any of the above categories: they are not humans and cannot be classified as human-to-human relationships; they are not gods, in a sense they are equal to humans, not gods who created humans, so they cannot be classified as human-to-the-Divine relationships; they are also not ruthless in nature, they are sentient beings but have different origins from humans, so they cannot be classified as human-to-nature relationships.

Based on these two reasons, a new kind of relationship was established: relationship between human and new civilization.

71: Futurology

72: Artificial SuperIntelligence

73: Artificial Life

74: Solar System Civilization

75: Galactic Civilization

76: Cosmic Civilization

## 4 HKC numbering method

HKC uses dotted hexadecimal numbering to achieve maximum expansion.

The format is ABC.X.Y, with a total of 5 levels. **The length of a code equals its level**: each further digit or segment goes one level down. The first three levels A, B and C are hexadecimal digits (0-9, A-F), each level expressing up to 16 major categories; the last two levels X and Y are separated by decimal points "." and use sequential decimal numbers, and each level can be expanded to a maximum of 255. Therefore, the maximum code of this classification method is FFF.255.255, far exceeding the amount of classifications currently required by human knowledge.

| Level | Code | Name | Type |
| --- | --- | --- | --- |
| 1 | 6 | Technology | System |
| 2 | 68 | Information | Category |
| 3 | 682 | Computer | Discipline |
| 4 | 682.2 | Programming Language | Domain |
| 5 | 682.2.9 | Go | Subdomain |

- A: Represents the knowledge **System**. For example, 0 represents philosophy, 1 represents religion, 6 represents technology;

- B: Represents the **Category** under system A. For example, in technology 6, 8 represents information, that is, 68;

- C: Represents the **Discipline** under category B. For example, in information 68, 2 represents computer, that is, 682;

- X: Represents the **Domain** under discipline C. For example, in computer 682, 3 represents software engineering, that is, 682.3. The maximum value is 255;

- Y: Represents the **Subdomain** under domain X. For example, in software engineering 682.3, 1 represents requirement and design, that is, 682.3.1. The maximum value is 255;

A 0 after the first position represents an overview class. For example, 60 is Technology Overview and 682.0 is Computer Overview. 60 and 6 are two different classes.

X and Y are integers, not decimal fractions. For example, 682.10 is on the same level as 682.1, not below it.

Since each discipline or domain has a different number of classifications, a code does not need all 5 levels. For example, "Judaism" is coded as 12. Historically Judaism has not had many branches and its teachings are relatively complete and unified, so it has no lower levels.


## 5 HKC Scope of Use

Due to its high expandability, HKC can not only classify traditional books in libraries, but also classify the numerous electronic publications in the information society, and is more suitable for classifying future human knowledge.


## 6 Download

The latest version from [hkc.wiki](https://hkc.wiki/en/):

| Language | Folder | Bookmark | JSON |
| --- | --- | --- | --- |
| 简体中文 | [Download](https://hkc.wiki/downloads/hkc-folder-zh-hans.zip) | [Download](https://hkc.wiki/downloads/hkc-bookmark-zh-hans.zip) | [Download](https://hkc.wiki/downloads/hkc-json-zh-hans.zip) |
| English | [Download](https://hkc.wiki/downloads/hkc-folder-en-us.zip) | [Download](https://hkc.wiki/downloads/hkc-bookmark-en-us.zip) | [Download](https://hkc.wiki/downloads/hkc-json-en-us.zip) |
| Français | [Download](https://hkc.wiki/downloads/hkc-folder-fr-fr.zip) | [Download](https://hkc.wiki/downloads/hkc-bookmark-fr-fr.zip) | [Download](https://hkc.wiki/downloads/hkc-json-fr-fr.zip) |
| Español | [Download](https://hkc.wiki/downloads/hkc-folder-es-es.zip) | [Download](https://hkc.wiki/downloads/hkc-bookmark-es-es.zip) | [Download](https://hkc.wiki/downloads/hkc-json-es-es.zip) |
| Русский | [Download](https://hkc.wiki/downloads/hkc-folder-ru-ru.zip) | [Download](https://hkc.wiki/downloads/hkc-bookmark-ru-ru.zip) | [Download](https://hkc.wiki/downloads/hkc-json-ru-ru.zip) |
| العربية | [Download](https://hkc.wiki/downloads/hkc-folder-ar-sa.zip) | [Download](https://hkc.wiki/downloads/hkc-bookmark-ar-sa.zip) | [Download](https://hkc.wiki/downloads/hkc-json-ar-sa.zip) |

- **Folder**: empty folders in the structure of HKC. Unzip them and use them to organize your files.
- **Bookmark**: an HTML file that you can import into a browser.
- **JSON**: the whole HKC classification, for queries with jq and similar tools.


## 7 License

The HKC classification and the content of this repository are licensed under the [Creative Commons Attribution-NoDerivatives 4.0 International License (CC BY-ND 4.0)](https://creativecommons.org/licenses/by-nd/4.0/). The rights holder is Gordon Wang. See [LICENSE](./LICENSE) for the full text.

- You may use and share it, also commercially, with credit to "HKC, Gordon Wang, https://hkc.wiki" and a link to the license.
- You may modify it for your own use, but you must not share a modified version, including translations and extended versions.

Earlier versions of this repository remain under the license they were published with (Apache License 2.0 or GPL 3.0).


**Recommended reading**

Introduction to Domain Knowledge: [https://zhishi.io/articles/dtnDKwlge2jElmrt](https://zhishi.io/articles/dtnDKwlge2jElmrt)


**References**

[1] DDC: https://en.wikipedia.org/wiki/Dewey_Decimal_Classification

[2] UDC: https://en.wikipedia.org/wiki/Universal_Decimal_Classification

[3] LCC: https://en.wikipedia.org/wiki/Library_of_Congress_Classification

[4] CLC:   
https://zh.wikipedia.org/wiki/%E4%B8%AD%E5%9B%BD%E5%9B%BE%E4%B9%A6%E9%A6%86%E5%88%86%E7%B1%BB%E6%B3%95

[5] Fang Zhaohui "Middle School" and "Western Learning": Reinterpreting Modern Chinese Academic History  https://www.aisixiang.com/data/50428.html
