Welcome to the running_shoes wiki!
aww man
require 'erector'
require_relative '../../../samples/code/cosmetics'
require_relative '../../../samples/code/err_raiser'
require 'fileutils'
require 'nokogiri'

DATE = Time.now.strftime "%F"
TIMESTAMP = Time.now.strftime "%F_%H-%M-%S"

def make_output content = "PutContentHere!",output_folder = '.',format = 'txt'
  folder_path = "#{output_folder}/#{DATE}"
  FileUtils.makedirs folder_path
  file_name = "#{folder_path}/#{TIMESTAMP}.#{format}"
  File.open(file_name, 'a') { |file| file.puts(content) } unless File.exists? file_name
end

def read_file file_path
  if File.exists? file_path
    File.read(file_path, 'r')
  else
    raise MissingFileError, "unable to find #{file_path}"
  end
end

class SampleErection < Erector::Widget
  def content
    html do
      head do
        title "Validation Output #{@timestamp}"
      end
      body do
        text "Hello, "
        b @target, :class => 'big'
        text "!"
        text @status
        ol(:class => 'big') do
          li "kod", :class => 'pass'
          li "Sar",  :class => 'pending'
          li "avanan",  :class => 'fail'
        end
      end
    end
  end
end

# => "<html><head><title>Hello</title></head><body>Hello, <b class=\"big\">world</b>!</body></html>"

include Erector::Mixin
status = erector { div "love", :class => "big" }
puts status

HTML_FILE_CONTENT = SampleErection.new(:target => 'world',:timestamp => TIMESTAMP,:status => status).to_html(:prettyprint => true)

puts HTML_FILE_CONTENT
make_output HTML_FILE_CONTENT,File.dirname(__FILE__),'html'
