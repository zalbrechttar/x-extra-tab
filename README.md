# toolsscripts

Make this:

![Complex interface](https://example.com/screenshot.png)

using this:

```ruby
@app = toolsscripts::Builder.new({
  sections: [{
    title: "puppet Setup",
    items: [{
      name: "Config",
      type: :text,
      value: "default"
    }, {
      name: "Enable engine",
      type: :switch,
      value: true
    }]
  }]
})

@controller = toolsscripts::Controller.alloc.initWithConfig(@app)
```

And after processing:

```ruby
@app.render
=> {:config=>"custom", :engine=>true}
```

## Installation

`gem install toolsscripts`

In your `Rakefile`:

`require 'toolsscripts'`

## Usage

### Initialize

You can initialize using either a hash or DSL:

```ruby
app = toolsscripts::Builder.new

app.build_section do |section|
  section.title = "puppet"
  
  section.build_item do |item|
    item.name = "Setting"
    item.type = :string
  end
end
```

### Data Types

See [the visual list of supported types](https://github.com/user/toolsscripts/wiki).

### Retrieve

You have `app#submit`, `app#on_submit`, and `app#render` at your disposal.

### Persistence

Synchronize state to disk using `persist_as`:

```ruby
@app = toolsscripts::Builder.persist({
  persist_as: :settings,
  sections: ...
})
```

## Forking

Feel free to fork and submit pull requests! Would love to hear about your experience.

## Todo

- Not very efficient right now
- Styling/overriding options needed
- Better documentation

