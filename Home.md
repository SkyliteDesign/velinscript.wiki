# 📚 VelinScript Dokumentation - Zentrale Übersicht

Willkommen zur vollständigen Dokumentation von VelinScript 3.1.0!

---

## 🚀 Schnellstart

**Neu hier?** Starte mit dem [Getting Started Guide](guides/getting-started)!

- **[Warum VelinScript? Pitch + Wow-Example + 5-Minuten-Tutorial](../bauplan/VELINSCRIPT_PITCH_START)**
- **[📖 Getting Started](guides/getting-started)** - Dein erster Einstieg in VelinScript
- **[📋 Language Specification](language/specification)** - Vollständige Sprachspezifikation
- **[🎯 Wann nutze ich was?](wann-nutze-ich-was)** - Entscheidungshilfe für Tools und Features
- **[📑 Dokumentations-Index](DOKUMENTATIONS-INDEX)** ✅ (Neu in 3.1.0) - Vollständiger Index aller Dokumentationen

---

## 📖 Tutorials & Guides

### Grundlagen
- **[Tutorial 1: Basics](guides/tutorial-1-basics)** - Variablen, Funktionen, Structs
- **[Tutorial 2: APIs](guides/tutorial-2-apis)** - API-Entwicklung mit VelinScript
- **[Tutorial 3: Security](guides/tutorial-3-security)** - Security-Features
- **[Tutorial 4: Database](guides/tutorial-4-database)** - Datenbank-Integration
- **[Tutorial 5: Validation](guides/tutorial-5-validation)** - Input-Validierung
- **[Tutorial 6: Authentication](guides/tutorial-6-authentication)** - Auth-Systeme

### Erweiterte Features
- **[Tutorial 7: ML/LLM](guides/tutorial-7-ml)** - Machine Learning & LLM-Integration
- **[Tutorial 8: Intelligence](guides/tutorial-8-intelligence)** - VelinAutoDoc, VelinPipeline, @Flow
- **[Type Inference & Code Ordering](guides/tutorial-type-inference)** ✅ (Neu in 3.1.0) - Automatische Type-Inference und Code-Sortierung
- **[ML Training](guides/tutorial-ml-training)** - ML Model Training
- **[VelinFlow](guides/velin-flow)** - Transaktionales Flow-Management
- **[API-Keys Setup](guides/api-keys-setup)** - 🔑 API-Keys Konfiguration

### Spezielle Themen
- **[Pattern Matching](guides/tutorial-pattern-matching)** - Erweiterte Pattern Matching
- **[Closures](guides/tutorial-closures)** - Lambda Functions
- **[Collections](guides/tutorial-collections)** - Collections Library
- **[HTTP Client](guides/tutorial-http-client)** - HTTP Client Library
- **[String Interpolation](guides/tutorial-string-interpolation)** - Format-Strings
- **[Debugger](guides/tutorial-debugger)** - Debugging in VS Code
- **[OAuth2](guides/tutorial-oauth2)** - OAuth2-Integration
- **[Privacy](guides/tutorial-privacy)** - Privacy-Features
- **[SeaORM](guides/tutorial-seaorm)** - SeaORM-Integration

### Weitere Guides
- **[Advanced](guides/advanced)** - Erweiterte Konzepte
- **[Backend](guides/backend)** - Backend-Entwicklung
- **[Security](guides/security)** - Security-Best-Practices
- **[AI/ML](guides/ai-ml)** - KI & Machine Learning
- **[Auto-Imports](guides/auto-imports)** - Automatische Imports
- **[Plugin Development](guides/plugin-development)** - Plugin-Entwicklung
- **[CLI-Referenz](guides/cli-reference)** ✅ (Neu in 3.1.0) - Vollständige CLI-Referenz
- **[Vektor-Datenbanken](guides/vektor-datenbanken)** ✅ (Neu in 3.1.0) - Semantische Suche & RAG

---

## 📚 API-Referenz

### Standardbibliothek
- **[Standard Library](api/standard-library)** - Vollständige API-Referenz (50+ Module, 200+ Funktionen)
- **[Decorators](api/decorators)** - Alle verfügbaren Decorators
- **[Frameworks](api/frameworks)** - Framework-Integration
- **[OpenAPI](api/openapi)** - OpenAPI-Support
- **[Test Module](api/test_module)** - Testing-API

---

## 🏗️ Architektur

### Core-Architektur
- **[Compiler Architecture](architecture/compiler-architecture)** - Pass-System und Core
- **[Pass-Verlauf & Funktionsweise](architecture/pass-verlauf)** ✅ (Neu in 3.1.0) - Detaillierte Erklärung aller Passes
- **[Fehlerbehandlung & Lösungsvorschläge](architecture/error-handling)** ✅ (Neu in 3.1.0) <- 25.01.2026 -> Extra - Umfassendes Fehlerbehandlungssystem
- **[ParserPass](architecture/parser-pass)** ✅ (Neu in 3.1.0) - Parsing & Modul-Auflösung
- **[DesugaringPass](architecture/desugaring-pass)** ✅ (Neu in 3.1.0) - Syntaktischer Zucker Transformation
- **[CodeOrderingPass](architecture/code-ordering-pass)** ✅ (Neu in 3.1.0) - Automatische Code-Sortierung
- **[Module Resolution](architecture/module-resolution)** - Wie Module aufgelöst werden
- **[Code Generation](architecture/code-generation)** - Codegen-System
- **[Framework Integration](architecture/framework-integration)** - Multi-Framework Support

### Erweiterte Features
- **[Type Inference](architecture/type-inference)** ✅ (Neu in 3.1.0) - Automatische Type-Inference System
- **[Code Ordering](architecture/code-ordering)** ✅ (Neu in 3.1.0) - Automatische Code-Sortierung
- **[Multi-Target Compilation](architecture/multi-target-compilation)** - 8 Zielsprachen Support
- **[IR-Repräsentation](architecture/ir-representation)** - Intermediate Representation
- **[Borrow Checker](architecture/borrow-checker)** - Ownership & Borrowing System
- **[Parallelization](architecture/parallelization)** - Automatische Parallelisierung
- **[Prompt Optimizer](architecture/prompt-optimizer)** - 90%+ Token-Ersparnis

### KI-Features
- **[AI Compiler Passes](architecture/ai-compiler-passes)** - KI-basierte Code-Analyse
- **[System Generation](architecture/system-generation)** - Boilerplate-freie System-Generierung

---

## 🛠️ Tools

### Entwickler-Tools
- **[VS Code Extension](tools/vscode-extension)** - IDE-Integration
- **[LSP](tools/lsp)** - Language Server Protocol
- **[Debugger](tools/debugger)** - DAP Debugger Server
- **[Linter](tools/linter)** - Code-Qualitätsanalyse
- **[Formatter](tools/formatter)** - Code-Formatierung
- **[Hot Reload](tools/hot-reload)** - Automatisches Neuladen

### Code-Generierung
- **[Code Generation](tools/code-generation)** - Code-Generierung
- **[Library Generator](tools/library-generator)** - Automatische Bibliotheks-Generierung
- **[API Doc Generator](tools/api-doc-generator)** - API-Dokumentationsgenerator
- **[Boilerplate Generator](tools/boilerplate-generator)** - Boilerplate-Generierung

### Testing & Qualität
- **[Test Runner](tools/test-runner)** - Test-Ausführung
- **[Dead Code Detector](tools/dead-code-detector)** - Ungenutzten Code finden
- **[Security Scanner](tools/security-scanner)** - Security-Vulnerabilities scannen
- **[Profiler](tools/profiler)** - Performance-Profiling
- **[Benchmark Runner](tools/benchmark-runner)** - Benchmark-Ausführung

### Weitere Tools
- **[Package Manager](tools/package-manager)** - Dependency Management
- **[REPL](tools/repl)** - Read-Eval-Print-Loop
- **[Runtime Inspector](tools/runtime-inspector)** - Runtime-Analyse
- **[Dependency Graph](tools/dependency-graph)** - Abhängigkeits-Graph
- **[Bundle Analyzer](tools/bundle-analyzer)** - Bundle-Analyse
- **[Backup & Rollback](tools/backup-rollback)** - Backup-Management
- **[Auto Repair](tools/auto-repair)** - Automatische Reparatur

### Tools-Übersicht
- **[TOOLS_ÜBERSICHT](tools/TOOLS_ÜBERSICHT)** - Vollständige Übersicht aller Tools

---

## 💡 Beispiele

### Code-Beispiele
- **[Multi-Target Examples](examples/multi-target-examples)** - Beispiele für alle 8 Zielsprachen
- **[AI Smart Home](examples/08-ai-smart-home)** - Smart Home Beispiel

### Projekt-Beispiele
Siehe [examples/](../../examples/) für vollständige Beispiel-Projekte:
- **[System Diagnosis](system-diagnose)** ✅ (Neu in 3.1.0) - Umfassendes System Monitoring und Security Checks (2,372 LoC)
- **[01-hello-api](../../examples/01-hello-api/)** - Einfaches Einstiegsbeispiel
- **[02-llm-chat](../../examples/02-llm-chat/)** - LLM-Integration
- **[05-ultimate-showcase](../../examples/05-ultimate-showcase/)** - Alle Features
- **[Custom Recommender](../../examples/custom-recommender/)** - Production-Ready Recommendation System

---

## 🔍 Sprache

### Sprachspezifikation
- **[Language Specification](language/specification)** - Vollständige Sprachspezifikation
- **[Basics](language/basics)** - Grundlagen der Sprache

---

## 📋 Entscheidungshilfe

**[Wann nutze ich was?](wann-nutze-ich-was)** - Umfassende Entscheidungshilfe für:
- Entwicklung & Code-Qualität
- Debugging & Entwicklung
- Testing & Qualitätssicherung
- Performance & Optimierung
- Code-Generierung & Automatisierung
- Security & Sicherheit
- Package Management
- Intelligence Features
- API-Entwicklung
- KI & Machine Learning

---

## 🆘 Hilfe & Support

- **[Getting Started](guides/getting-started)** - Erste Schritte
- **[Häufige Probleme](guides/getting-started.md#häufige-probleme)** - Lösungen für häufige Probleme
- **[Forum & Support](https://forum.birdapi.de/forum/)** - Community-Support
- **[GitHub Issues](https://github.com/SkyliteDesign/velinscript/issues)** - Bug Reports
- **[Discussions](https://github.com/SkyliteDesign/velinscript/discussions)** - Diskussionen

---

## 📝 Beitragen

- **[CONTRIBUTING.md](../../CONTRIBUTING)** - Wie man beiträgt
- **[Plugin Development](guides/plugin-development)** - Plugin-Entwicklung

---

**Letzte Aktualisierung:** 2026-02-02  
**Version:** 3.1.0
