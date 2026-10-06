# Setup project

## 1. Create Flutter project
```
$flutter create demo_app
$cd demo_app
$flutter run
```

## 2. Install [Claude's plugin of Flutter](https://docs.flutter.dev/ai/get-started)
```
$claude plugin marketplace add flutter/agent-plugins

$claude plugin install dart-flutter@dart-flutter
$claude plugin install dart-flutter@dart-flutter -s project

$claude plugin marketplace list
```

## 3. Create Flutter's Skill

## 4. Install [Figma MCP](https://www.figma.com/mcp-catalog/)
```
$claude plugin install figma@claude-plugins-official


$claude mcp add --transport http figma https://mcp.figma.com/mcp
```

Login to Figma in Claude code
```
$claude

>/mcp
```

## 5. Prompt
```
/flutter-dev implment  feature from req @requirements/login-frontend.md 

create code in folder demo_app
```