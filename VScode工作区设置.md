{
  "editor.formatOnType": true,
  "editor.formatOnSave": true,

"editor.tabSize": 2,

"editor.renderWhitespace": "none",

"editor.fontSize": 14,

"editor.formatOnPaste": true,
// vetur插件格式化使用beautify内置规则

"vetur.format.defaultFormatter.html": "js-beautify-html",
// 配置emmet是否启用tab展开缩写

"emmet.triggerExpansionOnTab": true,

// 配置emmet对文件类型的支持，比如vue后缀文件按照html文件来进行emmet扩写

"emmet.syntaxProfiles": {

"vue-html": "html",

"vue": "html",

"javascript": "javascriptreact",

// xml类型文件默认都是单引号，开启对非单引号的emmet识别

"xml": {

"attr_quotes": "single"

}

},，// 是否开启eslint检测

"eslint.enable": true,

// 文件保存时，是否自动根据eslint进行格式化

"eslint.autoFixOnSave": true,

"eslint.validate": [

"javascript",

"javascriptreact",

{

"language": "html",

"autoFix": true

},

{

"language": "vue",

"autoFix": true

}

],
// 如果为true，将使用单引号而不是双引号

"prettier.singleQuote": true,

// 细节,配置gitlen中git提交历史记录的信息显示情况

"gitlens.advanced.messages": {

"suppressCommitHasNoPreviousCommitWarning": false,

"suppressCommitNotFoundWarning": false,

"suppressFileNotUnderSourceControlWarning": false,

"suppressGitVersionWarning": false,

"suppressLineUncommittedWarning": false,

"suppressNoRepositoryWarning": false,

"suppressResultsExplorerNotice": false,

"suppressUpdateNotice": true,

"suppressWelcomeNotice": false

},
// 在react的jsx中添加对emmet的支持

"emmet.includeLanguages": {

"jsx-sublime-babel-tags": "javascriptreact"

},
// VScode 文件搜索区域配置

"search.exclude": {

"**/dist": true,

"**/build": true,

"**/elehukouben": true,

"**/.git": true,

"**/.gitignore": true,

"**/.svn": true,

"**/.DS_Store": true,

"**/.idea": true,

"**/.vscode": false,

"**/yarn.lock": true,

"**/tmp": true

},

// 排除文件搜索区域，比如node_modules(贴心的默认设置已经屏蔽了)

"files.exclude": {

"**/.idea": true,

"**/yarn.lock": true,

"**/tmp": true

},


}