# Domain Distinction Rules - Engineering Rules vs System Documentation

**Last Updated**: 2025-08-22T20:50:00Z  
**Purpose**: Clear rules for distinguishing between engineering rules and system documentation to prevent misclassification  
**Category**: Engineering Rule - Classification Standard  
**Location Validation**: This engineering rule belongs in operations/engineeringrules/ because it prescribes HOW TO classify content properly

---

## 🎯 **CRITICAL DISTINCTION**

### **The One Key Question**
```yaml
classification_question:
  primary_question: "Is this content PRESCRIPTIVE (telling HOW TO) or DESCRIPTIVE (explaining WHAT IS)?"
  
  prescriptive_answer:
    content_type: "Rules, standards, protocols, processes, guidelines"
    location: "operations/engineeringrules/"
    purpose: "Tells people HOW TO work within the system"
    
  descriptive_answer:
    content_type: "Specifications, explanations, descriptions, architecture"
    location: "core/system-documentation/"
    purpose: "Explains WHAT the system is and how it works"
```

---

## 📋 **CLEAR EXAMPLES**

### **Engineering Rules (Prescriptive - HOW TO)**
```yaml
engineering_rules_examples:
  file_generation_rules:
    content: "Rules for HOW TO place files systematically"
    location: "operations/engineeringrules/file-generation-rules.md"
    
  memory_rules:
    content: "Rules for HOW TO manage memory bank properly"
    location: "operations/engineeringrules/memory-rules.md"
    
  documentation_rules:
    content: "Standards for HOW TO document according to Nexus standards"
    location: "operations/engineeringrules/documentation-rules.md"
    
  automatic_placement_patterns:
    content: "Rules for HOW TO prevent file placement mistakes"
    location: "operations/engineeringrules/automatic-placement-patterns.md"
```

### **System Documentation (Descriptive - WHAT IS)**
```yaml
system_documentation_examples:
  intelligent_reference_system:
    content: "Specification of WHAT the intelligent reference system is and how it works"
    location: "core/system-documentation/specifications/intelligent-reference-system.md"
    
  automatic_context_update_system:
    content: "Specification of WHAT the context update system is and how it functions"
    location: "core/system-documentation/specifications/automatic-context-update-system.md"
    
  context_map:
    content: "Description of WHAT the system structure is and how components relate"
    location: "core/system-documentation/architecture/context-map.md"
    
  smart_context_loading_guide:
    content: "Description of WHAT smart context loading is and how it works"
    location: "core/system-documentation/implementation-guides/smart-context-loading-guide.md"
```

---

## 🔧 **CLASSIFICATION VALIDATION PATTERN**

### **Built-In Classification Headers**
```yaml
classification_headers:
  
  # FOR ENGINEERING RULES
  engineering_rule_header:
    format: |
      **Category**: Engineering Rule - {Specific Type}
      **Location Validation**: This engineering rule belongs in operations/engineeringrules/ because it prescribes HOW TO {specific activity}
      
  # FOR SYSTEM DOCUMENTATION  
  system_documentation_header:
    format: |
      **Category**: Documentation - {Specific Type}
      **Location Validation**: This documentation belongs in core/system-documentation/{subcategory}/ because it describes WHAT {system aspect} is
```

### **Quick Classification Test**
```yaml
quick_test:
  question_1: "Does this content tell someone HOW TO do something?"
  answer_yes: "Engineering Rule → operations/engineeringrules/"
  
  question_2: "Does this content explain WHAT something is or how it works?"
  answer_yes: "System Documentation → core/system-documentation/"
  
  validation: "If both answers are yes, split into separate files"
```

---

**📋 DOMAIN DISTINCTION PROMISE**: Clear classification rules that prevent confusion between prescriptive engineering rules and descriptive system documentation through simple validation questions and built-in header patterns.
