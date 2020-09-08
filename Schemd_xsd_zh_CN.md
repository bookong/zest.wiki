# 单元测试用例文件格式说明

* [XSD 文档](https://github.com/bookong/zest/blob/master/src/main/resources/com/github/bookong/zest/zest-data-1.0.xsd)

## Zest 元素

* Zest 元素是根元素
* 定义如下：

```xml
<xsd:element name="Zest">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element name="Description" type="xsd:string"/>
            <xsd:element ref="data:Sources"/>
            <xsd:element ref="data:Param"/>
        </xsd:sequence>
        <xsd:attribute name="Version" type="xsd:float" default="1.0"/>
        <xsd:attribute name="CurrentTime" type="xsd:string"/>
    </xsd:complexType>
</xsd:element>

<xsd:element name="Sources">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Source" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>

<xsd:element name="Param">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:ParamField" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>
```

### 属性

![Zest 元素属性](http://bookong.github.io/zest/images/xsd/zest_attr.png)

#### Version

* 版本
* 可选，默认为 1.0

#### <a id="a_attr_current_time">CurrentTime</a>

* 数据源当前时间。
* 可选，默认为空
* 格式为 "yyyy-MM-dd'T'HH:mm:ss.SSSX" 其中 "X" is ISO 8601 时区表示。
    * 例如北京时间 "2020-08-09 10:12:00" 表示为 "2020-08-09T10:12:00.000+08:00"
* 这个属性的目的是为了测试与当前时间有关的查询情况，这个时间会被当成你当前的时间。
* 当设定了这个值后，用来初始化数据库的数据如果是日期类型，自动进行偏移运算再写入。进行验证时也会自动计算偏移值再验证。

### 子元素

![Zest 子元素](http://bookong.github.io/zest/images/xsd/zest_element.png)

#### Description

* 单元测试的描述信息。
* 运行时会打印在日志中

#### Sources

* 数据源列表
* Sources 元素下面是一个 <a href="#a_source">Source 元素</a> 的列表，可以没有子元素。

#### Param

* 测试参数
* Param 元素下面是一个 <a href="#a_param_field">ParamField 元素</a> 的列表，可以没有子元素。

---

## <a id="a_source">Source 元素</a>

* 数据源：一个数据源表示对应的一个关系型数据库或者 MongoDB 库。
* 数据源必须对应 @ZestSource 注释绑定的操作器对象 （目前支持 javax.sql.DataSource 或 org.springframework.data.mongodb.core.MongoOperations ）这样才能通过操作器自动的初始化数据和验证。
* 定义如下：

```xml
<xsd:element name="Source">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Init"/>
            <xsd:element ref="data:Verify"/>
        </xsd:sequence>
        <xsd:attribute name="Id" type="xsd:NMTOKEN" use="required" />
    </xsd:complexType>
</xsd:element>
```

### 属性

![Source 元素属性](http://bookong.github.io/zest/images/xsd/source_attr.png)

#### Id

* 数据源 ID。
* 必须对应 @ZestSource(value = "someId") 绑定的值。

### 子元素

![Source 子元素](http://bookong.github.io/zest/images/xsd/source_element.png)

#### Init

* 参考 <a href="#a_init">Init 元素</a>

#### Verify

* 参考 <a href="#a_erify">Verify 元素</a>

---

## <a id="a_param_field">ParamField 元素</a>

* 测试参数字段。通过这个元素的内容自动组装测试参数对象，测试参数对象必须是 `com.github.bookong.zest.testcase.ZestParam` 的子类
* 定义如下：

```xml
<xsd:element name="ParamField">
    <xsd:complexType>
        <xsd:simpleContent>
            <xsd:extension base="xsd:string">
                <xsd:attribute name="Name" type="xsd:string" use="required" />
            </xsd:extension>
        </xsd:simpleContent>
    </xsd:complexType>
</xsd:element>
```

### 属性

![ParamField 元素](http://bookong.github.io/zest/images/xsd/parentField.png)

#### Name

* 测试参数对象的属性名称。

### 元素内容

* 元素内容用于自动给测试参数对象赋值。
    * 如果参数对象属性类型是基本类型、Integer、Long、Boolean、Double、Float 或 String。则元素内容经过直接转换后赋值。
    * 如果参数对象属性是时间类型（Date），且前面的 <a href="#a_attr_current_time">CurrentTime 属性</a> 不为空，则日期会自动转换后赋值。
    * 其他类型参数尝试将元素内容作为 JSON 内容解析后赋值。

---

## <a id="a_init">Init 元素</a>

---

## <a id="a_erify">Verify 元素</a>

---
