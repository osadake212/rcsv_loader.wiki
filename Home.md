### 1. Define the class that represent csv schema.

```ruby
class SampleCsv < RCsvLoader::Base
  column 'id'
  column 'file name', :file_name
end
```

if there is no headers in csv

```ruby
class SampleCsv < RCsvLoader::Base
  insert_headers ['id', 'file_name']
end
```

### 2. Load a csv file.

```ruby
sample = SampleCsv.load_csv file, csv_options
```

### 3. Get values with the accessor that is previously defined.

```ruby
rows = sample.where({ :id => '1' }) # return rows
rows.first.file_name                # each row have accessor method that is previously defined. 
```

### 4. Inheritance

Inheritance is available for csv with headers.

```ruby
class SampleCsv2 < SampleCsv
  column 'url'
end

sample = SampleCsv2.load_csv file, encoding: 'windows-31j:utf-8', headers: true
sample.all.first.id
```

### 5. Custom method.

Open class.

```ruby
class SampleCsv

  def method1
    puts "method1"
  end

  class Row
    
    def method2
      puts "method2"
    end

  end
end

sample.all.first.method2 # => "method2"
```