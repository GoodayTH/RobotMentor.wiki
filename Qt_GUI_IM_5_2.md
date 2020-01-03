### 목차

> 배울내용에 대한 Overview이다.

* [Drag initiation](#Drag-initiation)
* [Drag event methods](#Drag-event-methods)
* [Package Data](#Package-Data)
* [Prepare data for transfer](#Prepare-data-for-transfer)
* [Fire off the drag object](#Fire-off-the-drag-object)
* [Act on sent drag object in receiving widget](#Act-on-sent-drag-object-in-receiving-widget)
* [Subclass QMimeData](#Subclass-QMimeData)
* [](#)
* [](#)
* [](#)

---

### Drag initiation

```cpp
QDrag * drag = new QDrag(this);
QMimeData *  mineData = new QMineData;

mineData->setText(commentEdit->toPlainText());
drag->setMimeData(mimeData);
```

---

### Drag event methods

```cpp
void dragEnterEvent(QDragEnterEvent* event) override;
void dragMoveEvent(QDragMoveEvent* event) override;
void dragLeaveEvent(QDragLeaveEvent* event) override;
void dropEvent(QDropEvent* event) override;
```

---

### Package Data

```cpp
QByteArray itemData;
QDataStream dataStream(&itemData, QIODevice::WriteOnly);
dataStream << pixmap << QPoint(event->pos() - child->pos());

QMimeData * mimeData = new QMimeData;
mimeData->setData("application/x-qtcustomitem", itemData);
```

![](Qt_GUI_IM_5_2_Image_01.png)

---

### Prepare data for transfer

```cpp
QDrag * drag = new QDrag(this);
drag->setMimeData(mimeData);
drag->setPixmap(pixmap);
```

![](Qt_GUI_IM_5_2_Image_02.png)

---

### Fire off the drag object

```cpp
if(drag->exec(Qt::CopyAction | Qt::MoveAction,
            Qt::CopyAction)==Qt::MoveAction) {
    // Moving
    // Get rid of the original object
} else
{
    // Copying
    // Keep original copy intact
}
```

---

### Act on sent drag object in receiving widget

```cpp
void Containter::dragEnterEvent(QDragEnterEvent* event) 
{
    qDebug() << "Possible action : " << event->possibleActions();
    if(event->mimeData()->hasFormat("application/x-qtcustomitem")) {
        if(event->source() == this) {
            event->setDropAction(Qt::MoveAction);
            event->accept();
            // or 
            // event->ignore();
        } else {
            event->acceptProposedAcion();
        }
    } else {
        event->ignore();
    }
    }
}
```

---

### Subclass QMimeData

```cpp
class PixmapMime : public QMimeData
{
    Q_OBJECT
public:
    explicit PixmapMime(QPixmap pix, QPoint offset, QString description);

    QPixmap pix() const;
    QPoint offset() const;

public:
    QStringList formats() const override;
protected:
    QVariant retrieveData(const QString& mimetype, QVariant::Type preferredType) const override;
private:
    QPixmap mPix;
    QPoint mOffset;
    QStringList mimeMormats;
    QString description;
};
```