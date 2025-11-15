# Branching Report

## Merge Statistics
- Total number of merges: 5
- Fast-forward merges: 2
- 3-way merges: 1
- Merges with conflicts: 2

## Branch History
```bash
*   02f3853 Merge branch 'documentation'
|\  
| * 79adae2 Update README.md file
|/  
*   afc51c8 Merge branch 'feature/header-update' with conflict resolution
|\  
| * bacd7f9 Update header to v2.0
* | 3c0f1ae Customize blog title
|/  
*   0f0d5a9 Merge branch 'feature/design'
|\  
| * fe93d43 Improve design and add navigation
* | ea5190d Add comments section
|/  
* 02eee6b Add posts page and functionality
* e1958fe Initial project setup
```


## Lessons Learned
Я изучил для себя новую тему в рамках обучения VCS Git - ветвление, а также то, как решать конфликты в Git при слиянии веток. В рамках модуля я разобрал, как создавать ветку, переключаться между ветками, сливать изменения в основную ветку, а также удалять неактуальные ветки. Особенно при прохождения практикума была удобна команда создания и переключения (2 в 1):
```bash
git checkout -b <branch_name>
```