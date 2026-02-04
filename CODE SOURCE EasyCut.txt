import os
from PyQt5.QtWidgets import (
    QApplication, QMainWindow, QFileDialog, QPushButton, QVBoxLayout, QHBoxLayout, QWidget, QGraphicsView, QGraphicsScene,
    QGraphicsPixmapItem, QMessageBox, QGraphicsRectItem, QLabel, QDesktopWidget, QStyle
)
from PyQt5.QtGui import QPixmap, QPen, QColor, QPainter, QImage
from PyQt5.QtCore import Qt, QRectF
from fpdf import FPDF
import fitz  # PyMuPDF
from datetime import datetime


class PDFImageExtractor(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Easy Cut")
        self.setGeometry(100, 100, 800, 600)
        
        # Get the screen size
        screen = QDesktopWidget().screenGeometry()
        screen_width = screen.width()
        screen_height = screen.height()

        # Set the window size to screen size
        self.setGeometry(0, 0, screen_width if screen_width else 800, screen_height if screen_height else 600)  # x, y, width, height
        self.showMaximized()
        
        # Variable permettant d'indiquer si on est en présence de suite ou pas
        self.suite_active = False

        # Initialize UI elements
        self.init_ui()

        # Variables to manage images and cropping
        self.pdf_path = None
        self.pdf_name = None
        self.image_paths = []
        self.current_index = -1
        self.crop_start = None
        self.crop_rect_item = None
        self.selected_zones = []
        self.base_output_folder = None
        self.extracted_images_folder = None
        self.cropped_images_folder = None
        self.pdf_folder = None
        self.captured_crops = []  # Tableau pour stocker les découpes
        self.last_cropped_image = None  # Dernière image recadrée

        # Variables pour le redimensionnement
        self.is_resizing = False

        # Zoom variables
        self.zoom_factor = 1.0
        self.min_zoom = 0.1
        self.max_zoom = 5.0
        

    def init_ui(self):
        self.layout = QVBoxLayout()

        # Top bar with open PDF button
        self.top_bar = QWidget()
        self.top_layout = QHBoxLayout()
        self.open_pdf_btn = QPushButton("Ouvrir un PDF")
        self.open_pdf_btn.setIcon(self.style().standardIcon(QStyle.SP_DirOpenIcon))
        self.open_pdf_btn.setToolTip("Sélectionner et ouvrir un fichier PDF")
        self.open_pdf_btn.clicked.connect(self.open_pdf)
        self.top_layout.addWidget(self.open_pdf_btn)
        self.top_layout.addStretch()
        self.top_bar.setLayout(self.top_layout)
        self.layout.addWidget(self.top_bar)

        # Image view taking most space
        self.image_view = QGraphicsView()
        self.scene = QGraphicsScene()
        self.image_view.setScene(self.scene)
        self.image_view.setMinimumSize(600, 400)
        self.layout.addWidget(self.image_view, 1)  # Stretch factor 1

        # Labels widget
        self.labels_widget = QWidget()
        self.labels_layout = QHBoxLayout()
        self.page_info_label = QLabel("Page --- / ---")
        self.labels_layout.addWidget(self.page_info_label)
        self.labels_layout.addStretch()
        self.crop_suite_label = QLabel("Insértion de suite: " + ("Activée" if self.suite_active else "Désactivée"))
        self.labels_layout.addWidget(self.crop_suite_label)
        self.labels_widget.setLayout(self.labels_layout)
        self.layout.addWidget(self.labels_widget)

        # Bottom toolbar with buttons
        self.toolbar = QWidget()
        self.toolbar_layout = QHBoxLayout()

        self.prev_page_btn = QPushButton("Précédent")
        self.prev_page_btn.setIcon(self.style().standardIcon(QStyle.SP_ArrowLeft))
        self.prev_page_btn.setToolTip("Aller à l'image précédente")
        self.prev_page_btn.clicked.connect(self.prev_image)
        self.prev_page_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.prev_page_btn)

        self.next_page_btn = QPushButton("Suivant")
        self.next_page_btn.setIcon(self.style().standardIcon(QStyle.SP_ArrowRight))
        self.next_page_btn.setToolTip("Aller à l'image suivante")
        self.next_page_btn.clicked.connect(self.next_image)
        self.next_page_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.next_page_btn)

        self.toolbar_layout.addStretch()

        # Zoom controls
        self.zoom_out_btn = QPushButton("-")
        self.zoom_out_btn.setIcon(self.style().standardIcon(QStyle.SP_ArrowDown))
        self.zoom_out_btn.setToolTip("Zoom arrière")
        self.zoom_out_btn.clicked.connect(self.zoom_out)
        self.zoom_out_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.zoom_out_btn)

        self.zoom_in_btn = QPushButton("+")
        self.zoom_in_btn.setIcon(self.style().standardIcon(QStyle.SP_ArrowUp))
        self.zoom_in_btn.setToolTip("Zoom avant")
        self.zoom_in_btn.clicked.connect(self.zoom_in)
        self.zoom_in_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.zoom_in_btn)

        self.fit_view_btn = QPushButton("Ajuster")
        self.fit_view_btn.setIcon(self.style().standardIcon(QStyle.SP_TitleBarMaxButton))
        self.fit_view_btn.setToolTip("Ajuster l'image à la vue")
        self.fit_view_btn.clicked.connect(self.fit_to_view)
        self.fit_view_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.fit_view_btn)

        self.toolbar_layout.addStretch()

        self.suite_btn = QPushButton("Suite")
        self.suite_btn.setIcon(self.style().standardIcon(QStyle.SP_ComputerIcon))  # Placeholder icon
        self.suite_btn.setToolTip("Activer/désactiver l'insertion de suite")
        self.suite_btn.clicked.connect(self.suite_action)
        self.suite_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.suite_btn)

        self.delete_last_crop_btn = QPushButton("Supprimer")
        self.delete_last_crop_btn.setIcon(self.style().standardIcon(QStyle.SP_TrashIcon))
        self.delete_last_crop_btn.setToolTip("Supprimer la dernière découpe")
        self.delete_last_crop_btn.clicked.connect(self.delete_last_crop)
        self.delete_last_crop_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.delete_last_crop_btn)

        self.finish_btn = QPushButton("Finaliser")
        self.finish_btn.setIcon(self.style().standardIcon(QStyle.SP_DialogSaveButton))
        self.finish_btn.setToolTip("Finaliser et enregistrer le PDF")
        self.finish_btn.clicked.connect(self.create_final_pdf)
        self.finish_btn.setEnabled(False)
        self.toolbar_layout.addWidget(self.finish_btn)

        self.toolbar.setLayout(self.toolbar_layout)
        self.layout.addWidget(self.toolbar)

        self.container = QWidget()
        self.container.setLayout(self.layout)
        self.setCentralWidget(self.container)

        # Apply modern stylesheet
        self.setStyleSheet("""
            QMainWindow {
                background-color: #e3f2fd;
            }
            QPushButton {
                background-color: #2196f3;
                border: 1px solid #1976d2;
                border-radius: 5px;
                padding: 8px 16px;
                font-size: 12px;
                color: #ffffff;
            }
            QPushButton:hover {
                background-color: #1976d2;
            }
            QPushButton:pressed {
                background-color: #0d47a1;
            }
            QPushButton:disabled {
                background-color: #bbdefb;
                color: #90caf9;
            }
            QLabel {
                font-size: 12px;
                color: #0d47a1;
            }
            QGraphicsView {
                border: 1px solid #1976d2;
                background-color: #ffffff;
            }
        """)

    def open_pdf(self):
        try:
            pdf_path, _ = QFileDialog.getOpenFileName(self, "Ouvrir un fichier PDS", "", "PDF Files (*.pdf)")
            if pdf_path:
                self.pdf_path = pdf_path
                self.pdf_name = os.path.splitext(os.path.basename(pdf_path))[0]

                output_folder = QFileDialog.getExistingDirectory(self, "Choisir le dossier de destination",
                                                                 os.path.expanduser("~"))
                if output_folder:
                    self.base_output_folder = output_folder
                else:
                    self.base_output_folder = os.getcwd()

                os.makedirs(self.base_output_folder, exist_ok=True)
                self.extracted_images_folder = os.path.join(self.base_output_folder,
                                                            f"{self.pdf_name}_extracted_images")
                os.makedirs(self.extracted_images_folder, exist_ok=True)
                self.cropped_images_folder = os.path.join(self.base_output_folder, f"{self.pdf_name}_cropped_images")
                os.makedirs(self.cropped_images_folder, exist_ok=True)

                self.pdf_folder = os.path.join(self.base_output_folder, f"{self.pdf_name}_PDFs")
                os.makedirs(self.pdf_folder, exist_ok=True)

                self.extract_images()
                self.load_image(0)

        except Exception as e:
            print(f"Error opening PDF: {e}")
            QMessageBox.critical(self, "Error", f"Error opening PDF: {e}")

    def extract_images(self):
        try:
            if not self.pdf_path:
                return

            doc = fitz.open(self.pdf_path)
            self.image_paths = []

            dpi = 170
            zoom_factor = dpi / 72

            for page_number in range(len(doc)):
                page = doc[page_number]
                matrix = fitz.Matrix(zoom_factor, zoom_factor)
                pix = page.get_pixmap(matrix=matrix)
                image_path = os.path.join(self.extracted_images_folder,
                                          f"{self.pdf_name}_image_page_{page_number + 1}.png")
                pix.save(image_path)
                self.image_paths.append(image_path)

            self.current_index = 0
            # self.save_crop_btn.setEnabled(True)
            self.next_page_btn.setEnabled(len(self.image_paths) > 1)
            self.prev_page_btn.setEnabled(len(self.image_paths) > 1)
            self.suite_btn.setEnabled(True)
            self.finish_btn.setEnabled(True)
            self.zoom_out_btn.setEnabled(True)
            self.zoom_in_btn.setEnabled(True)
            self.fit_view_btn.setEnabled(True)

            self.update_page_info()

        except Exception as e:
            print(f"Error extracting images: {e}")
            QMessageBox.critical(self, "Error", f"Error extracting images: {e}")

    def load_image(self, index):
        try:
            if index < 0 or index >= len(self.image_paths):
                return

            self.scene.clear()
            self.current_index = index
            image_path = self.image_paths[index]
            pixmap = QPixmap(image_path)

            self.image_item = QGraphicsPixmapItem(pixmap)
            self.scene.addItem(self.image_item)
            self.image_view.fitInView(self.image_item, Qt.KeepAspectRatio)

            self.crop_start = None
            self.crop_rect_item = None
            self.selected_zones.clear()

            self.scene.mousePressEvent = self.start_crop
            self.scene.mouseMoveEvent = self.update_crop
            self.scene.mouseReleaseEvent = self.end_crop

            self.update_page_info()

        except Exception as e:
            print(f"Error loading image: {e}")
            QMessageBox.critical(self, "Error", f"Error loading image: {e}")

    def update_page_info(self):
        total_pages = len(self.image_paths)
        self.page_info_label.setText(f"Page {self.current_index + 1} / {total_pages}")

    def start_crop(self, event):
        if event.button() == Qt.LeftButton:
            self.crop_start = event.scenePos()
            if self.crop_rect_item:
                self.scene.removeItem(self.crop_rect_item)

            pen = QPen(QColor("red"))
            pen.setWidth(2)
            self.crop_rect_item = QGraphicsRectItem()
            self.crop_rect_item.setPen(pen)
            self.scene.addItem(self.crop_rect_item)

            self.is_resizing = False  # Reset resizing state

    def update_crop(self, event):
        if self.crop_start:
            current_pos = event.scenePos()
            rect = QRectF(self.crop_start, current_pos).normalized()
            self.crop_rect_item.setRect(rect)

    def end_crop(self, event):
        if self.crop_start:
            cropped_image_suffix = datetime.now().strftime("%Y%m%d%H%M%S") + ("_suite" if self.suite_active else "")
            print("End crop " + cropped_image_suffix)
            rect = self.crop_rect_item.rect().toRect()
            original_pixmap = self.image_item.pixmap()
            cropped_image = original_pixmap.copy(rect)

            cropped_image_path = os.path.join(self.cropped_images_folder,
                                                f"{self.pdf_name}_{cropped_image_suffix}.png")
            cropped_image.save(cropped_image_path, quality=100)

            # Ajouter la découpe au tableau
            self.captured_crops.append(cropped_image_path)
            self.last_cropped_image = cropped_image_path  # Stocker la dernière capture

            self.delete_last_crop_btn.setEnabled(True)
            # self.create_pdf_vertical_btn.setEnabled(True)
            
            if(self.suite_active):
                self.suite_action()
            
            ####
            
            self.selected_zones.append(self.crop_rect_item.rect())
            self.crop_start = None
            self.redraw_selected_zones()

    def redraw_selected_zones(self):
        for zone in self.selected_zones:
            rect_item = QGraphicsRectItem(zone)
            pen = QPen(QColor("red"))
            pen.setWidth(2)
            rect_item.setPen(pen)
            self.scene.addItem(rect_item)

    # def save_crops(self):
    #     try:
    #         if not self.image_item or not self.selected_zones:
    #             QMessageBox.warning(self, "Warning", "No crop region selected.")
    #             return

    #         saved_images = []

    #         for idx, zone in enumerate(self.selected_zones):
    #             rect = zone.toRect()
    #             original_pixmap = self.image_item.pixmap()
    #             cropped_image = original_pixmap.copy(rect)

    #             cropped_image_path = os.path.join(self.cropped_images_folder,
    #                                               f"{self.pdf_name}_cropped_page_{self.current_index + 1}_{idx + 1}.png")
    #             cropped_image.save(cropped_image_path, quality=100)
    #             saved_images.append(cropped_image_path)

    #             # Ajouter la découpe au tableau
    #             self.captured_crops.append(cropped_image_path)
    #             self.last_cropped_image = cropped_image_path  # Stocker la dernière capture

    #         if saved_images:
    #             saved_images_str = "\n".join(saved_images)
    #             QMessageBox.information(self, "Saved", f"Cropped images saved:\n{saved_images_str}")

    #         self.delete_last_crop_btn.setEnabled(True)
    #         self.create_pdf_vertical_btn.setEnabled(True)

    #     except Exception as e:
    #         print(f"Error saving crops: {e}")
    #         QMessageBox.critical(self, "Error", f"Error saving crops: {e}")

    def suite_action(self):
        self.suite_active = False if self.suite_active else True
        self.crop_suite_label.setText("Insértion de suite: " + ("Activée" if self.suite_active else "Désactivée"))
        print("Suite: ", self.suite_active)
        # try:
        #     if self.current_index <= 0:
        #         QMessageBox.warning(self, "Warning", "No previous page to combine with.")
        #         return

        #     # Obtenir le chemin de la dernière capture de la page précédente
        #     previous_page_index = self.current_index - 1
        #     previous_crops = sorted([f for f in os.listdir(self.cropped_images_folder) if
        #                              f.startswith(f"{self.pdf_name}_cropped_page_{previous_page_index + 1}")])

        #     if previous_crops:
        #         previous_capture_path = os.path.join(self.cropped_images_folder,
        #                                              previous_crops[-1])  # Dernière capture de la page précédente
        #     else:
        #         QMessageBox.warning(self, "Warning", "No previous captures found.")
        #         return

        #     # Vérifier si une découpe est disponible
        #     if not self.last_cropped_image:
        #         QMessageBox.warning(self, "Warning", "No captured crop to combine.")
        #         return

        #     # Combiner la dernière découpe avec la capture actuelle
        #     combined_image = self.combine_images([previous_capture_path, self.last_cropped_image])

        #     if combined_image:
        #         combined_name = f"{self.pdf_name}_combined_page_{previous_page_index + 1}_{self.current_index + 1}.png"
        #         combined_path = os.path.join(self.cropped_images_folder, combined_name)
        #         combined_image.save(combined_path)

        #         QMessageBox.information(self, "Success", f"Combined image saved to {combined_path}")

        # except Exception as e:
        #     print(f"Error during suite action: {e}")
        #     QMessageBox.critical(self, "Error", f"Error during suite action: {e}")

    # def combine_images(self, image_paths):
    #     try:
    #         images = [QImage(path) for path in image_paths if os.path.exists(path)]
    #         if not images:
    #             return None

    #         # Calculer la largeur maximale et la hauteur totale
    #         max_width = max(img.width() for img in images)
    #         total_height = sum(img.height() for img in images)

    #         # Créer une nouvelle image vide
    #         combined_image = QImage(max_width, total_height, QImage.Format_ARGB32)
    #         combined_image.fill(Qt.transparent)

    #         # Coller les images une par une
    #         painter = QPainter(combined_image)
    #         current_y = 0
    #         for img in images:
    #             painter.drawImage(0, current_y, img)
    #             current_y += img.height()
    #         painter.end()

    #         return combined_image

    #     except Exception as e:
    #         print(f"Error combining images: {e}")
    #         return None

    def delete_last_crop(self):
        try:
            cropped_images = sorted(os.listdir(self.cropped_images_folder))
            if cropped_images:
                print(len(self.selected_zones))
                self.selected_zones.pop()
                print(len(self.selected_zones))
                self.redraw_selected_zones()
                
                last_crop = cropped_images[-1]
                last_crop_path = os.path.join(self.cropped_images_folder, last_crop)

                os.remove(last_crop_path)
                QMessageBox.information(self, "Deleted", f"Deleted crop: {last_crop}")

                if len(cropped_images) == 1:
                    self.delete_last_crop_btn.setEnabled(False)

            else:
                QMessageBox.warning(self, "Warning", "No crops to delete.")

        except Exception as e:
            print(f"Error deleting last crop: {e}")
            QMessageBox.critical(self, "Error", f"Error deleting last crop: {e}")

    # def create_vertical_pdf(self):
    #     try:
    #         if not os.listdir(self.cropped_images_folder):
    #             QMessageBox.warning(self, "Attention", "Aucune image recadrée à ajouter au PDF.")
    #             return

    #         output_pdf_path = os.path.join(self.base_output_folder, f"{self.pdf_name}.pdf")

    #         pdf = FPDF(unit="pt")
    #         pdf.set_auto_page_break(auto=True, margin=15)

    #         pdf_width = 842
    #         pdf_height = 595

    #         images_added = 0
    #         added_images = set()  # Ensemble pour suivre les images ajoutées

    #         for image_file in sorted(os.listdir(self.cropped_images_folder)):
    #             if "_suite" in image_file:
    #                 image_path = os.path.join(self.cropped_images_folder, image_file)

    #                 if os.path.exists(image_path) and os.path.getsize(image_path) > 0:
    #                     # Vérifier si l'image a déjà été ajoutée
    #                     if image_path not in added_images:
    #                         # Obtenir les dimensions de l'image
    #                         img = QImage(image_path)
    #                         img_width = img.width()
    #                         img_height = img.height()

    #                         # Calculer le facteur d'échelle
    #                         # scale_x = pdf_width / img_width
    #                         # scale_y = pdf_height / img_height
    #                         # scale_factor = min(scale_x, scale_y)

    #                         # Calculer les dimensions de l'image redimensionnée
    #                         # scaled_width = img_width * scale_factor
    #                         # scaled_height = img_height * scale_factor

    #                         # Calculer la position X pour centrer l'image
    #                         # x_position = (pdf_width - scaled_width) / 2
    #                         # y_position = (pdf_height - scaled_height) / 2

    #                         pdf.add_page(format=(img_width, img_height))
    #                         pdf.image(image_path, x=0, y=0, w=img_width, h=img_height)

    #                         images_added += 1
    #                         added_images.add(image_path)  # Ajouter l'image à l'ensemble

    #         if images_added == 0:
    #             QMessageBox.warning(self, "Attention", "Aucune image valide à ajouter au PDF.")
    #             return

    #         pdf.output(output_pdf_path)
    #         QMessageBox.information(self, "Succès", f"PDF vertical créé à {output_pdf_path}")

    #     except Exception as e:
    #         print(f"Error creating vertical PDF: {e}")
    #         QMessageBox.critical(self, "Error", f"Error creating vertical PDF: {e}")

    def create_final_pdf(self):
        try:
            if not os.listdir(self.cropped_images_folder):
                QMessageBox.warning(self, "Attention", "Aucune image recadrée à ajouter au PDF.")
                return

            output_pdf_path = os.path.join(self.base_output_folder, f"{self.pdf_name}.pdf")

            pdf = FPDF(unit="pt")
            pdf.set_auto_page_break(auto=True, margin=25)

            images_added = 0
            added_images = set()  # Ensemble pour suivre les images ajoutées

            suite_combined_cropped_images = []
            suite_group = []
            for image_file in sorted(os.listdir(self.cropped_images_folder)):
                if "_suite" in image_file:
                    suite_group.append(image_file)
                else:
                    if(suite_group):
                        suite_combined_cropped_images.append(suite_group)
                        suite_group = []
                    suite_combined_cropped_images.append(image_file)
            
            if(suite_group):
                suite_combined_cropped_images.append(suite_group)
                
            i = 0
            while i < len(suite_combined_cropped_images):
                if isinstance(suite_combined_cropped_images[i], list):  # Vérifier si c'est une liste
                    if i > 0:  # Vérifier qu'il y a un élément précédent
                        suite_combined_cropped_images[i].insert(0, suite_combined_cropped_images[i - 1])  # Ajouter l'élément précédent à la liste
                        del suite_combined_cropped_images[i - 1]  # Supprimer l'élément précédent
                        i -= 1  # Réajuster l'index après suppression
                i += 1
            
            for image in suite_combined_cropped_images:
                if isinstance(image, list):
                    pdf_widths = []
                    pdf_heights = []
                    pdf_y = 0
                    
                    for suite_image_index, suite_image in enumerate(image):
                        image_path = os.path.join(self.cropped_images_folder, suite_image)

                        if os.path.exists(image_path) and os.path.getsize(image_path) > 0:
                            img = QImage(image_path)
                            img_width = img.width()
                            img_height = img.height()
                            
                            # pdf_width = max(pdf_width, img_width)
                            # pdf_height = pdf_height + img_height
                            pdf_widths.append(img_width)
                            pdf_heights.append(img_height)
                    
                    for suite_image_index, suite_image in enumerate(image):
                        image_path = os.path.join(self.cropped_images_folder, suite_image)

                        if os.path.exists(image_path) and os.path.getsize(image_path) > 0:
                            # Vérifier si l'image a déjà été ajoutée
                            if image_path not in added_images:
                                # Obtenir les dimensions de l'image
                                img = QImage(image_path)
                                img_width = img.width()
                                img_height = img.height()

                                if(suite_image_index == 0):
                                    pdf.add_page('', (max(pdf_widths), sum(pdf_heights)))
                                else:
                                    pdf_y = pdf_y + pdf_heights[suite_image_index - 1]

                                pdf.image(image_path, x=0, y=pdf_y, w=img_width, h=img_height)

                                images_added += 1
                                added_images.add(image_path)
                else:
                    image_path = os.path.join(self.cropped_images_folder, image)

                    if os.path.exists(image_path) and os.path.getsize(image_path) > 0:
                        # Vérifier si l'image a déjà été ajoutée
                        if image_path not in added_images:
                            # Obtenir les dimensions de l'image
                            img = QImage(image_path)
                            img_width = img.width()
                            img_height = img.height()

                            pdf.add_page(format=(img_width, img_height))
                            pdf.image(image_path, x=0, y=0, w=img_width, h=img_height)

                            images_added += 1
                            added_images.add(image_path)

            if images_added == 0:
                QMessageBox.warning(self, "Attention", "Aucune image valide à ajouter au PDF.")
                return

            pdf.output(output_pdf_path)
            QMessageBox.information(self, "Succès", f"PDF créé: {output_pdf_path}")

        except Exception as e:
            print(f"Error creating vertical PDF: {e}")
            QMessageBox.critical(self, "Error", f"Error creating vertical PDF: {e}")


    # def save_all_crops_to_pdf(self):
    #     try:
    #         if not os.listdir(self.cropped_images_folder):
    #             QMessageBox.warning(self, "Attention", "Aucune image recadrée à enregistrer.")
    #             return

    #         output_pdf_folder = self.base_output_folder
    #         output_pdf_path = os.path.join(output_pdf_folder, f"{self.pdf_name}_Combined_done.pdf")

    #         pdf = FPDF(unit="pt")
    #         pdf.set_auto_page_break(0)

    #         pagewise_crops = {}

    #         for image_file in sorted(os.listdir(self.cropped_images_folder)):
    #             if "cropped_page_" in image_file:
    #                 page_number = int(image_file.split("_page_")[1].split("_")[0])
    #                 if page_number not in pagewise_crops:
    #                     pagewise_crops[page_number] = []
    #                 pagewise_crops[page_number].append(os.path.join(self.cropped_images_folder, image_file))

    #         page_numbers = sorted(pagewise_crops.keys())
    #         for i in range(0, len(page_numbers) - 1, 2):
    #             page1_images = pagewise_crops[page_numbers[i]]
    #             page2_images = pagewise_crops[page_numbers[i + 1]]

    #             max_cuts = max(len(page1_images), len(page2_images))

    #             for crop_index in range(max_cuts):
    #                 combined_images = []

    #                 if crop_index < len(page1_images):
    #                     combined_images.append(page1_images[crop_index])
    #                 if crop_index < len(page2_images):
    #                     combined_images.append(page2_images[crop_index])

    #                 combined_image = self.combine_images(combined_images)
    #                 if combined_image:
    #                     combined_name = f"{self.pdf_name}_combined_page_{page_numbers[i]}_page_{page_numbers[i + 1]}_crop_{crop_index + 1}.png"
    #                     combined_path = os.path.join(self.cropped_images_folder, combined_name)
    #                     combined_image.save(combined_path)

    #                     pdf.add_page(orientation="P")

    #                     image_width = combined_image.width()
    #                     image_height = combined_image.height()
    #                     pdf_width = 842
    #                     pdf_height = 595

    #                     scale_x = pdf_width / image_width
    #                     scale_y = pdf_height / image_height
    #                     scale_factor = min(scale_x, scale_y)

    #                     scaled_width = image_width * scale_factor
    #                     scaled_height = image_height * scale_factor

    #                     x_position = (pdf_width - scaled_width) / 2
    #                     y_position = (pdf_height - scaled_height) / 2

    #                     pdf.image(combined_path, x=x_position, y=y_position, w=scaled_width, h=scaled_height)

    #                     pdf.set_font("Arial", size=12)
    #                     pdf.set_y(-15)
    #                     pdf.cell(0, 10, f"Page {i // 2 + 1}", 0, 0, 'C')

    #         pdf.output(output_pdf_path)
    #         QMessageBox.information(self, "Success", f"PDF saved to {output_pdf_path}")

    #     except Exception as e:
    #         print(f"Error saving PDF: {e}")
    #         QMessageBox.critical(self, "Error", f"Error saving PDF: {e}")

    def next_image(self):
        if self.current_index < len(self.image_paths) - 1:
            self.load_image(self.current_index + 1)

    def prev_image(self):
        if self.current_index > 0:
            self.load_image(self.current_index - 1)

    def zoom_in(self):
        if self.zoom_factor < self.max_zoom:
            self.zoom_factor *= 1.2
            if self.zoom_factor > self.max_zoom:
                self.zoom_factor = self.max_zoom
            self.apply_zoom()

    def zoom_out(self):
        if self.zoom_factor > self.min_zoom:
            self.zoom_factor /= 1.2
            if self.zoom_factor < self.min_zoom:
                self.zoom_factor = self.min_zoom
            self.apply_zoom()

    def fit_to_view(self):
        self.zoom_factor = 1.0
        self.image_view.fitInView(self.image_item, Qt.KeepAspectRatio)

    def apply_zoom(self):
        self.image_view.resetTransform()
        self.image_view.scale(self.zoom_factor, self.zoom_factor)

if __name__ == "__main__":
    import sys

    app = QApplication(sys.argv)
    window = PDFImageExtractor()
    window.show()
    sys.exit(app.exec_())
