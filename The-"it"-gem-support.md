While there is no plugin for the [`it` gem](https://github.com/iGEL/it) yet, its support can be added easily with a monkey-patch like the one below:

```ruby
# lib/i18n/tasks/it.rb
module I18n::Tasks::Scanners
  PatternScanner.prepend Module.new do
    protected
    def translate_call_re
      Regexp.union(super, /(?<=^|[^\w'\-.]|[^\w'\-]It\.|It\.)it/)
    end
  end
  
  RubyAstScanner.class_eval do
    RECEIVER_MESSAGES = remove_const(:RECEIVER_MESSAGES) +
      [nil, AST::Node.new(:const, [nil, :It])].product(%i[it])
  end
end
```

```yaml
# config/i18n-tasks.yml.erb
<% require './lib/my_custom_scanner' %>
```

This monkey-patch requires i18n-tasks v0.9.14+.