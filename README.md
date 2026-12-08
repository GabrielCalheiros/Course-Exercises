# Course-Exercises

Repositório pessoal de consulta contendo exercícios práticos desenvolvidos durante estudos de programação em diferentes cursos e linguagens.

> [!NOTE]
> Este repositório existe para consulta pessoal e registro de aprendizado, preservando os enunciados e soluções originais.

---

## Estrutura do Repositório

```text
Course-Exercises/
├── Bash/               # Scripts de estudo para instalação/limpeza de servidores (LAMP/MySQL)
├── course_bootstrap/   # Exercícios de Bootstrap 5 (CDN, Compiled e NPM)
├── java_script/        # 26+ exercícios práticos de JavaScript, HTML e CSS (calculadora, blackjack, extensão, etc.)
├── php/                # 38 exercícios de PHP (sintaxe básica, formulários e Orientação a Objetos)
├── python/             # 22+ exercícios de Python (sintaxe, POO, NumPy, Pandas, Regex, etc.)
├── Yii/                # Configuração inicial (.bowerrc)
└── README.md
```

## Dependências Locais Observadas

- `course_bootstrap/NPM/node_modules/` contém dependências locais do Bootstrap instaladas via npm (preservadas como estão; não versionadas se ignoradas).
- Os exercícios em `java_script/` e `course_bootstrap/` são estáticos e podem ser abertos diretamente no navegador.
- Os scripts em `python/` utilizam Python 3 (alguns exercícios específicos importam `numpy` e `pandas`).
- Os exercícios em `php/` podem ser executados via PHP CLI (`php arquivo.php`) ou servidor local (`php -S localhost:8000`).
